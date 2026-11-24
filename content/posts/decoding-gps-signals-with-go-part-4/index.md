+++
date = '2026-11-24T17:22:13+01:00'
title = "Decoding GPS signal with GO (part 4)"
description = "We upgrade to 2nd-order tracking loops, solve bit boundary synchronization, validate Hamming parity, and decode the exact atomic date and time (TOW & Week Number) directly from GPS subframes."
tags = ["gps", "golang", "sdr", "rtl-sdr", "dsp"]
+++

Previously, we made some improvements in order to speed up the acquisition using Fast Fourier Transforms and find the preamble in a subframe.

## Refactor

A lot of water has flowed under the bridge since the last article. So, before starting to code again, I've moved all the signal / DSP-related code into a proper namespace, "signal" (`c688438b0cd73ddee748ce7101b4491ed789878a`). I've also switched the direct console output to an event bus with subscribers; it's more useful and non-blocking for the DSP. I would love to make a TUI for it, and decoupling the data output will be required in order to avoid "spaghetti" code. (`cdea1788ecdccfc4ad3d52635b3f0c1ce0768b47`)

## Dataception: We need to go deeper

A quick reminder on navigation messages:
A navigation message is data that contains ephemeris, time of week, clock corrections, almanac, and ionosphere data based on models.
The navigation data is a simple bit stream transmitted at 50Hz (not superfast).

This data is encapsulated in frames of 1500 bits. At 50Hz, it takes 30 seconds to be received.
Also, a navigation message is made of 25 frames. 

If we add up everything, we have `1500 bits x 25 frames = 37,500 bits`. In theory, a message could be received in... `30 seconds x 25 frames = 750 seconds = 12.5 minutes`. It's very long...
But don't be afraid because we don't need all the frames at once to work, and in each frame, there is up to date data !

In each frame, there are five subframes of 300 bits. The first three contain the satellite data that needs quick updates (ephemeris and clock correction), and the two remaining contain system data like UTC data, ionosphere data, or the almanac of the whole constellation. This does not need fast refreshing, so those are updated every 12.5 minutes.
In a subframe, there are 10 words containing 30 bits, and each word takes 0.6 seconds to be retrieved.

The first word of a subframe is the TLM (Telemetry) word (it contains the preamble). The second word is the HOW (Hand Over Word), or the time of the week of the next subframe, so it's synchronized.

Okay, so now that we understand the layout, what is what ?

- **Subframe 1**: Satellite clock correction terms and GPS Clock (Week number)
- **Subframe 2**: Precise ephemeris data part 1
- **Subframe 3**: Precise ephemeris data part 2
- **Subframe 4**: Ionosphere data, UTC data and almanac of satellites (25 to 32)
- **Subframe 5**: Almanac of satellites (1 to 24) and almanac reference time

Every 30 seconds, the subframes 1 to 3 are updated and new data is available. However, the subframes 4 and 5 need the totality of the message, so we need 25 frames in order to gather the data, a total of 12.5 minutes...

So now we need to store the data for each satellite and each subframe. We could create a struct for each satellite and fill the frames until they are ready to be processed. Since we know the length of each, we could try to make something useful to see live data.

## Making sense of all ones and zeros

I've been away from this project for months, last commit was from May 2026, I've left it at a point where I could read ones and zeros and find preambles, but it was really slow. I've since read a lot about the subject. Based on the points above, I should have a subframe with ten words every 30 seconds, and I should receive all subframes from all available satellites. In the last article, I was only able to receive `PRN 15` data.

I was missing something... I wasn't waiting for the WaitGroup at the end, so all 32 goroutines were closed and exited immediately. Also, passing `prn` and `channels[prn-1]` explicitly as arguments `(p, ch)` to the anonymous function guarantees deterministic value binding for each iteration and provides a clean scope for `defer wg.Done()`.

So, going from this :

```go
// Create channels for our 32 satellites
channels := make([]chan []complex128, 32)

for prn := 1; prn <= 32; prn++ {
	// Define a buffer of 10 chunks
	channels[prn-1] = make(chan []complex128, 10)

	// Start the state machine goroutine for this PRN
	go gps.RunChannel(prn, channels[prn-1], sampleRate)
}

...

// Close channels to let goroutines exit cleanly
for i := 0; i < 32; i++ {
	close(channels[i])
}
```

To this :

```go
// Create channels for our 32 satellites
channels := make([]chan []complex128, 32)

var wg sync.WaitGroup

for prn := 1; prn <= 32; prn++ {
	channels[prn-1] = make(chan []complex128, 500)
	wg.Add(1)

	go func(p int, ch chan []complex128) {
		defer wg.Done()
		gps.RunChannel(p, ch, sampleRate)
	}(prn, channels[prn-1])
}

...

// Close channels to let goroutines exit cleanly
for i := 0; i < 32; i++ {
	close(channels[i])
}

wg.Wait()
```

Was much better and now i could listen to all satellites concurrently but there is also an issue with the size of my buffer, it was too small because the main loop feeds all 32 channels sequentially in a single thread, one slow satellite channel like `PRN 15` stalls data ingestion for all 31 other satellites.

```go
channels[prn-1] = make(chan []complex128, 10) // 10ms buffer
```

versus now

```go
channels[prn-1] = make(chan []complex128, 500) // 500ms buffer
```

Increasing the buffer to 500 chunks (0.5 seconds of signal) decouples the I/Q reader from consumer processing variance. This absorbs temporary DSP load spikes, keeps the CPU cores saturated with useful work, and maximizes total pipeline throughput.

```shell
./bin/gps-decoder
[PRN 14] Signal acquired - SNR: 9.72. Switching to TRACKING
[PRN 15] Signal acquired - SNR: 11.46. Switching to TRACKING
[PRN 21] Signal acquired - SNR: 8.10. Switching to TRACKING
[PRN 20] Signal acquired - SNR: 8.62. Switching to TRACKING
[PRN 30] Signal acquired - SNR: 8.22. Switching to TRACKING
1[PRN 22] Signal acquired - SNR: 8.64. Switching to TRACKING
011[PRN 14] Signal acquired - SNR: 8.55. Switching to TRACKING
100110[PRN 14] Signal acquired - SNR: 9.08. Switching to TRACKING
11111[PRN 05] Signal acquired - SNR: 8.73. Switching to TRACKING
1111[PRN 22] Signal acquired - SNR: 8.20. Switching to TRACKING
0110011110[PRN 30] Signal acquired - SNR: 8.26. Switching to TRACKING
[PRN 15] Signal acquired - SNR: 10.81. Switching to TRACKING

--- PROGRESS: 5.0 seconds processed ---
00[PRN 23] Signal acquired - SNR: 8.42. Switching to TRACKING
1010[PRN 22] Signal acquired - SNR: 9.25. Switching to TRACKING
[PRN 14] Signal acquired - SNR: 9.53. Switching to TRACKING
010[PRN 20] Signal acquired - SNR: 11.34. Switching to TRACKING
1[PRN 05] Signal acquired - SNR: 8.73. Switching to TRACKING
01[PRN 30] Signal acquired - SNR: 8.14. Switching to TRACKING
000011[PRN 22] Signal acquired - SNR: 8.26. Switching to TRACKING
[PRN 14] Signal acquired - SNR: 8.68. Switching to TRACKING
1[PRN 15] Signal acquired - SNR: 8.94. Switching to TRACKING
001[PRN 21] Signal acquired - SNR: 8.50. Switching to TRACKING
[PRN 24] Signal acquired - SNR: 8.21. Switching to TRACKING
000101[PRN 22] Signal acquired - SNR: 8.89. Switching to TRACKING
0
--- PROGRESS: 10.0 seconds processed ---
```

Now we have something better, but it's still slow. I noticed in `channel.go` that the `RunChannel` function allows all 32 channels to call `AcquireFFT` simultaneously, which is too much... we can implement a semaphore to limit concurrent access.

```go
// acquireSemaphore limits concurrent FFT acquisitions to prevent CPU thrashing
var acquireSemaphore = make(chan struct{}, 4)

...

// Sleep penality
skipCounter := 0

for chunk := range sampleStream {

if skipCounter > 0 {
	skipCounter--
	continue
}

switch state {

case StateAcquiring:
	select {
	case acquireSemaphore <- struct{}{}:
		acquireResult := AcquireFFT(chunk, prn, sampleRate)
		<-acquireSemaphore
		
		if acquireResult.SNR > 8.0 {
				fmt.Printf("[PRN %02d] Signal acquired - SNR: %.2f. Switching to TRACKING\n", prn, acquireResult.SNR)
					...
		} else {
			skipCounter = 100 // Allow some time to recover from the noise
		}
	default:
		skipCounter = 20 // Pool is busy, wait for the next cycle
	}
...	
}
```

For the same execution time on my computer (5 seconds), I've successfully decoded 30 seconds of signal; the maximum was 10 seconds before. It's also much cleaner to read.

```shell
go build -o bin/gps-decoder cmd/gps-decoder/main.go
./bin/gps-decoder
[PRN 14] Signal acquired - SNR: 9.72. Switching to TRACKING
[PRN 20] Signal acquired - SNR: 8.62. Switching to TRACKING
[PRN 21] Signal acquired - SNR: 8.41. Switching to TRACKING

--- PROGRESS: 5.0 seconds processed ---
[PRN 23] Signal acquired - SNR: 8.42. Switching to TRACKING
[PRN 14] Signal acquired - SNR: 8.02. Switching to TRACKING
[PRN 22] Signal acquired - SNR: 10.25. Switching to TRACKING
[PRN 21] Signal acquired - SNR: 8.38. Switching to TRACKING
[PRN 20] Signal acquired - SNR: 9.14. Switching to TRACKING
[PRN 22] Signal acquired - SNR: 9.35. Switching to TRACKING

--- PROGRESS: 10.0 seconds processed ---
[PRN 14] Signal acquired - SNR: 9.51. Switching to TRACKING

--- PROGRESS: 15.0 seconds processed ---
[PRN 21] Signal acquired - SNR: 8.60. Switching to TRACKING
[PRN 20] Signal acquired - SNR: 10.50. Switching to TRACKING

--- PROGRESS: 20.0 seconds processed ---
[PRN 22] Signal acquired - SNR: 9.45. Switching to TRACKING
[PRN 15] Signal acquired - SNR: 9.27. Switching to TRACKING

--- PROGRESS: 25.0 seconds processed ---
00[PRN 30] Signal acquired - SNR: 8.04. Switching to TRACKING
0111001[PRN 15] Signal acquired - SNR: 13.39. Switching to TRACKING
0[PRN 20] Signal acquired - SNR: 10.56. Switching to TRACKING
011
--- PROGRESS: 30.0 seconds processed ---
```

Also, after watching a series of videos on GPS topics and the DSP behind them, I saw that there was a critical bug with the `acquireResult.BestPhase` in the same `channel.go`

```go
DLL: DLLState{
    CodePhase: float64(acquireResult.BestPhase), // <--- here
    Gain:      0.01,
}
```

It's not "wrong", but it won't work optimally because, as we saw, the DLL (Delay Lock Loop) operates on the C/A code and expects a phase in *chips* from `0` to `1023`.

However, `float64(acquireResult.BestPhase)` is a sample index ranging from `0` to `2000` (if the sample rate is 2 MHz). So, while it might "work" visually by luck when the index happens to be between `0` and `1023`, so half of the code phase range is essentially lost.

Using this formula :  $$\text{CodePhase (chips)} = \left(-\text{SampleIndex} \times \frac{1\,023\,000}{\text{sampleRate}}\right) \pmod{1023}$$

We can now convert our sample index into 1023 chips regardless of the sample rate. And this is the implementation :

```go
initCodePhase := math.Mod(-float64(acquireResult.BestPhase)*1023_000.0/sampleRate, 1023.0)

if initCodePhase < 0 {
    initCodePhase += 1023.0
}

...

DLL: DLLState{
    CodePhase: initCodePhase,
    Gain:      0.01,
}
```

Then a last thing that is bothering me and will certainly make things fails when we will use a real SDR to read the signal, is the stall mechanism when we are tracking a sat.

Currently, a sudden loss of "power" on a single 1ms cycle will halt the reading. In nature, noise, fading, or other interference will create losses, and we must account for that.

The current code looks like this

```go
if trackResult.PromptPower < 30.0 {
    state = StateAcquiring
    skipCounter = 500
    continue
}
```

Waiting `100ms` before switching back to `StateAcquiring` is a good way to keep the tracking strong. Also lowering the power threshold to `20.0` is a significant improvement.

```go
if trackResult.PromptPower < 20.0 {
    lossOfLockCount++
    if lossOfLockCount > 100 {
        state = StateAcquiring
        lossOfLockCount = 0
        skipCounter = 300
        continue
    }
} else {
    lossOfLockCount = 0
}
```

And now we are getting more and more data to process

```go
go build -o bin/gps-decoder cmd/gps-decoder/main.go
./bin/gps-decoder

--- PROGRESS: 5.0 seconds processed ---
[PRN 24] Signal acquired - SNR: 8.21. Switching to TRACKING
[PRN 15] Signal acquired - SNR: 10.20. Switching to TRACKING
10
--- PROGRESS: 10.0 seconds processed ---
0011111001001111111111011101000[PRN 05] Signal acquired - SNR: 8.79. Switching to TRACKING
01001[PRN 22] Signal acquired - SNR: 8.65. Switching to TRACKING
01110110110100010011000011001110[PRN 14] Signal acquired - SNR: 8.04. Switching to TRACKING
101100110101111011011100010000
--- PROGRESS: 15.0 seconds processed ---
001001110010100[PRN 20] Signal acquired - SNR: 10.94. Switching to TRACKING
01101100001110011101111111010110111100010100100101100111111111110
[PRN 05] Preamble found (Normal) 
10011100[PRN 30] Signal acquired - SNR: 8.96. Switching to TRACKING
110100100000111
[PRN 24] Preamble found (Inverted) 
001011000000110000000011000010101011101111110011100100011110001010010
[PRN 30] Preamble found (Inverted) 
0011101010001000000101010[PRN 21] Signal acquired - SNR: 8.29. Switching to TRACKING
1000001111
--- PROGRESS: 20.0 seconds processed ---
100101110001001011110000000101011110000111000101011111011100111010110000110011111110100101101101000001000000111110001100110
[PRN 24] Preamble found (Inverted) 
0010110
[PRN 20] Preamble found (Normal) 
1000101101010111101100011111001011110100011000111011111100000000000100000011111000001100011110010100100010101111111101010111
--- PROGRESS: 25.0 seconds processed ---
01011111101111011000101101101111110101011011100101001001010110101111001111000011010001001111101001111
[PRN 14] Preamble found (Inverted) 
001110001001110000101101011000000110011000011101100100
[PRN 05] Preamble found (Normal) 
11010100100011110100011101010000101010110101010010001011101111011010011010111
[PRN 22] Preamble found (Inverted) 
01100110001100011101000000111
--- PROGRESS: 30.0 seconds processed ---
```

Finally, I think we can skip the lock check of the tracking state, as we can later verify the data integrity using bit parity.

```go
if trackResult.IsLocked { // <--- I remove this part 
	ProcessNavigationData(prn, trackResult.I, &navState)
}
```

Now it's even faster to decode data, and we have something to "chew" on ! ! !

```shell
go build -o bin/gps-decoder cmd/gps-decoder/main.go
./bin/gps-decoder
[PRN 22] Signal acquired - SNR: 8.64. Switching to TRACKING
01010110000011110111011100100110110000110101110111011011000101001010010100101101010010100101010101000101
[PRN 22] Preamble found (Normal) 
101001010011001001100110110110110110110100101011010100101010010010110010101
--- PROGRESS: 5.0 seconds processed ---
11000110111101010101001111000100111101110[PRN 14] Signal acquired - SNR: 9.27. Switching to TRACKING
0011010110101[PRN 15] Signal acquired - SNR: 11.10. Switching to TRACKING
1011100101110010011010010111010011000100100111101011
[PRN 15] Preamble found (Normal) 
11010010001101111001[PRN 20] Signal acquired - SNR: 11.41. Switching to TRACKING
010111000111110001101001011100011101010111100011011001100111111011011011100110000010111111001011101011111011111111100001011000101111100101000001010101101010110001100110101010110000010101111010001111001010010101000110111111100110001110111001100101110001111100
[PRN 22] Preamble found (Normal) 
100111000010111010001001
[PRN 15] Preamble found (Normal) 
10011111011111101010010
[PRN 15] Preamble found (Inverted) 
001111100101111010011110111[PRN 05] Signal acquired - SNR: 8.31. Switching to TRACKING
101101001101001110100000001011010000111
[PRN 05] Preamble found (Inverted) 
0101010101100110000101011111011000011111000011101111010111110011110100011010010100101000111010000000001100101001100101111000101011110101000010000100110110010100
[PRN 15] Preamble found (Normal) 
111010101[PRN 30] Signal acquired - SNR: 8.93. Switching to TRACKING
1010101100101100110100101001110101110010101
[PRN 22] Preamble found (Inverted) 
0111100011111000110110011011000010111010010100000101101010000111011000000000001001001111001010000010010100111001000100001101000111001100100000010000101111101011100100011000111110
[PRN 05] Preamble found (Normal) 
100011
[PRN 14] Preamble found (Inverted) 
0100011000100001
[PRN 15] Preamble found (Normal) 
1110110101111110011010110001100000101000011000101000110001101111110110111000110111011010
--- PROGRESS: 10.0 seconds processed ---
```

## Time to upgrade the PLL and DLL tracking engine

Tracking and following GPS signals is simple in theory, but not so much in code. It's like trying to sing along to music played on the radio, but the radio is in the sky and moving really fast.

A quick refresh ELI5 style on `DLL` (Delay Lock Loop) and  `PLL` (Phase Locked Loop)

The `DLL` is there to keep the rhythm. It's like having three ears:

- `Prompt`: The ear that listens to the current rhythm.
- `Early`: The one that listens about half a chip in advance.
- `Late`: The same, but half a chip late.

The `DLL` tries to listen with all three ears. If the music syncs perfectly with `Early`, it means we are ahead, so we must slow down (lower the phase). If it syncs with `Late`, we must accelerate (increase the phase). Finally, if both are equal, we're perfectly in sync!

The `PLL` tries to correct our pitch so our voice sing the right note. The `I` component represents the right note's volume, while the `Q` component represents the false note / noise volume and our goal is to have `Q = 0`. If `Q` changes, the `PLL` accounts for it and adjusts the pitch of our voice (the Doppler frequency).

After digging into specialized online lectures and tutorials on professional GPS DSP architectures, it became clear that my initial first-order tracking loops were too naive for real-world signal conditions. To maximize signal retention and achieve optimal demodulation throughput without losing lock, I refactored the engine into a second-order, carrier-aided system.

#### 1. 2nd-Order PLL: Decoupling Frequency from Phase

**Why it was necessary:**
A 1st-order PLL creates an inefficient compromise:

- High gain reacts rapidly to phase jumps but introduces severe frequency jitter under noise.
- Low gain smooths Doppler estimation but creates phase lag, leaking useful signal energy from the in-phase channel ($I$) into the quadrature channel ($Q$) and corrupting navigation bits.

**The Improvement:**
A 2nd-order loop filter splits the correction into two specialized paths to optimize both stability and responsiveness:

- *Integral path (`GainI` in `UpdatePLL`):* Slowly integrates phase error to converge on the true satellite Doppler shift (Hz).
- *Proportional path (`GainP` in `TrackChunk`):* Instantly absorbs immediate phase jitter on each 1 ms chunk without destabilizing the Doppler NCO.

```go
// 1. Integral update for Doppler frequency (UpdatePLL)
state.DopplerFreq += state.PhaseError * gainI

// 2. Proportional correction on carrier phase (TrackChunk)
state.CarrierPhase += 2.0*math.Pi*state.PLL.DopplerFreq*0.001 + state.PLL.PhaseError*gainP
state.CarrierPhase = math.Mod(state.CarrierPhase, 2*math.Pi)
```

#### 2. DLL: Negative Feedback and Carrier Doppler Aiding

**Why it was necessary:**

*Feedback Direction* : In an Early-Minus-Late discriminator, when `Early > Late`, the local code replica is running ahead of the incoming signal. The loop must subtract the error (negative feedback) to pull the phase back toward the prompt peak.

*Dynamic Lag Elimination* : As satellites travel at high velocities, the Doppler shift alters both the carrier (1575.42 MHz) and the C/A code (1.023 MHz) in an exact ratio of **1540:1**. Without carrier aiding, the code loop experiences continuous tracking lag during acceleration.

**The Improvement**:
Applying negative feedback and injecting the tracked carrier Doppler directly into the code phase increment eliminates tracking lag and stabilizes code alignment.

```go
func UpdateDLL(earlyPower, latePower, dopplerFreq float64, state *DLLState) {
	sum := earlyPower + latePower
	if sum > 0 {
		state.CodeError = (earlyPower - latePower) / sum
	} else {
		state.CodeError = 0.0
	}

	// Dynamic carrier aiding + negative feedback correction
	codeDoppler := (dopplerFreq / 1540.0) * 0.001
	state.CodePhase += codeDoppler - state.CodeError*state.Gain

	// Wrap within [0, 1023) chips
	state.CodePhase = math.Mod(state.CodePhase, 1023.0)
	if state.CodePhase < 0 {
		state.CodePhase += 1023.0
	}
}
```

Now. We are ready, I think, to decode real data, finally...

```shell
go build -o bin/gps-decoder cmd/gps-decoder/main.go
./bin/gps-decoder
[PRN 15] Preamble found (Inverted) 
[PRN 15] Preamble found (Inverted) 
[PRN 14] Preamble found (Normal) 

--- PROGRESS: 5.0 seconds processed ---
[PRN 15] Preamble found (Normal) 
[PRN 15] Preamble found (Inverted) 
[PRN 14] Preamble found (Inverted) 
[PRN 15] Preamble found (Inverted) 
[PRN 14] Preamble found (Inverted) 
[PRN 20] Preamble found (Inverted) 
[PRN 14] Preamble found (Inverted) 
[PRN 15] Preamble found (Normal) 
[PRN 14] Preamble found (Inverted) 
```

## Time to decode the time

Every subframe contains a TLM and HOW word, as shown in the [IS-GPS-200N.pdf](https://archive.gps.gov/technical/icwg/IS-GPS-200N.pdf) on page 79.

![image-3.png](./attachments/image-3.png)

We can design a `store` in our GPS decoder that will handle the state of each satellite. This state represents the PRN, all retrieved subframes, and indices for the last TOW and Subframe ID.

This way, our software can decide to decode the data later or, if we're feeling motivated, put each byte into its dedicated space, following the `IS-GPS-200N` specifications like this :

#### Subframe 1

![image.png](./attachments/image.png)

#### Subframe 2

![image-1.png](./attachments/image-1.png)

#### Subframe 3

![image-2.png](./attachments/image-2.png)

I've intentionally skipped subframes 4 and 5 because we need 25 frames to make the complete message, as dictated in the specifications.

![image-4.png](./attachments/image-4.png)

So now we will focus only on the first 3 subframes for data, and all subframes for the TLM, HOW, and Parity.

```go
type SubframeHeader struct {
	SubframeID int       // 1 to 5 (identified in the HOW word)
	TOWCount   uint32    // raw counter (17 bits)
	TOW        float64   // Time of week in seconds (TOWCount * 6s)
	Timestamp  time.Time // Local time of reception
}

type Satellite struct {
	PRN         int
	LastHeader  SubframeHeader // Last validated TLM/HOW
	LastUpdated time.Time
}


type NavStore struct {
	Satellites map[int]*Satellite
}

func NewNavStore() *NavStore {
	return &NavStore{
		Satellites: make(map[int]*Satellite),
	}
}
```

This is the base of our `gps/store.go` that I'll inject into each process that decodes and finds preambles.

Now we have the 300 bits of data successfully extracted to the word decoder, but before that... We need to check the parity of the word using the Hamming Code algorithm.

![image-5.png](./attachments/image-5.png)

![image-6.png](./attachments/image-6.png)

This translates into the following:

```go
package gps

// CheckAndDecodeWord checks the parity of a 30-bit word and extracts the 24 bits of data.
// d29Star and d30Star are the 29th and 30th bits of the previous word.
func CheckAndDecodeWord(rawWord uint32, d29Star, d30Star uint32) (data uint32, ok bool, newD29, newD30 uint32) {
	// rawWord is a 30-bit word received MSB-first
	// The first bit received (d1) is at bit 29, last parity bit (d30) is at bit 0

	var d [31]uint32 // 1-indexed to match IS-GPS-200 specifications

	// We move the bits in the word into the d array
	for i := 1; i <= 30; i++ {
		d[i] = (rawWord >> (30 - i)) & 1
	}

	// 24 bits of data resolution: Di = di ^ D30*
	// So the data bits are the XOR of the received bits and the last parity bit of the previous word
	var D [31]uint32
	for i := 1; i <= 24; i++ {
		D[i] = d[i] ^ d30Star
	}

	// 6 bits of parity check according to IS-GPS-200 Table 20-XIV
	p1 := d29Star ^ D[1] ^ D[2] ^ D[3] ^ D[5] ^ D[6] ^ D[10] ^ D[11] ^ D[12] ^ D[13] ^ D[14] ^ D[17] ^ D[18] ^ D[20] ^ D[23]
	p2 := d30Star ^ D[2] ^ D[3] ^ D[4] ^ D[6] ^ D[7] ^ D[11] ^ D[12] ^ D[13] ^ D[14] ^ D[15] ^ D[18] ^ D[19] ^ D[21] ^ D[24]
	p3 := d29Star ^ D[1] ^ D[3] ^ D[4] ^ D[5] ^ D[7] ^ D[8] ^ D[12] ^ D[13] ^ D[14] ^ D[15] ^ D[16] ^ D[19] ^ D[20] ^ D[22]
	p4 := d30Star ^ D[2] ^ D[4] ^ D[5] ^ D[6] ^ D[8] ^ D[9] ^ D[13] ^ D[14] ^ D[15] ^ D[16] ^ D[17] ^ D[20] ^ D[21] ^ D[23]
	p5 := d30Star ^ D[1] ^ D[3] ^ D[5] ^ D[6] ^ D[7] ^ D[9] ^ D[10] ^ D[14] ^ D[15] ^ D[16] ^ D[17] ^ D[18] ^ D[21] ^ D[22] ^ D[24]
	p6 := d29Star ^ D[3] ^ D[5] ^ D[6] ^ D[8] ^ D[9] ^ D[10] ^ D[11] ^ D[13] ^ D[15] ^ D[19] ^ D[22] ^ D[23] ^ D[24]

	// Parity check
	valid := (p1 == d[25]) && (p2 == d[26]) && (p3 == d[27]) && (p4 == d[28]) && (p5 == d[29]) && (p6 == d[30])

	// 24 bits of data assembly D1..D24
	var data24 uint32

	for i := 1; i <= 24; i++ {
		data24 = (data24 << 1) | D[i]
	}

	return data24, valid, d[29], d[30]
}
```

Now we can begin to read, decode and validate each word of any subframes !

To start, we will update our `navigation_data.go` in order to separate preamble and word reading. For this, we will implement a basic state machine and update the `NavDataState` to store bits and the preamble inversion state.

```go
package gps

import (
	"time"

	"github.com/dayio/gps-decoder/internal/events"
)

type FrameSyncState int

const (
	SyncSearchingPreamble FrameSyncState = iota
	SyncCollecting
)

type NavDataState struct {
	BufferCount   int            // Counts up to 20ms
	Accumulator   float64        // Integrates the In-Phase (I) over 20ms
	ShiftRegister uint8          // 8 bit shift register (to find the preamble)
	SyncState     FrameSyncState // State machine for detecting the preamble and reading subframes
	IsInverted    bool           // When the preamble is inverted
	BitBuffer     [300]uint8     // Place to store current subframe
	BitIndex      int            // Write index into BitBuffer
}

func ProcessNavigationData(prn int, I float64, state *NavDataState, bus *events.Bus, store *NavStore) {

state.Accumulator += I
state.BufferCount++

if state.BufferCount < 20 {
	return
}

...

switch state.SyncState {
	case SyncSearchingPreamble:
	{
		// Push the bit into shift register
		state.ShiftRegister = (state.ShiftRegister << 1) | bit

		if state.ShiftRegister == 0x8B || state.ShiftRegister == 0x74 {
			
			state.IsInverted = state.ShiftRegister == 0x74

			for i := range 8 {
				state.BitBuffer[7-i] = (0x8B >> i) & 1
			}
			
			state.BitIndex = 8
			state.SyncState = SyncCollecting
		
			bus.Publish(events.Event{
				Timestamp: time.Now(),
				PRN:       prn,
				Type:      events.EventPreambleFound,
				Message:   fmt.Sprintf("Preamble found (Inverted: %t)", state.IsInverted),
			})
		}
		
	}
	
	case SyncCollecting:
	{
		// fmt.Printf("%d", bit)
	}
}

state.BufferCount = 0
state.Accumulator = 0.0

}
```

With this in place we can finally fill the `SyncCollecting` case and READ words. For reminder, we need to collect 300 bits of data and there is 10 words of 30 bits. We will have to slice and pack those 300 bits.

```go
func SliceBitsToWords(bits [300]uint8) [10]uint32 {
	var words [10]uint32
	for w := range 10 {
		var word uint32
		for b := range 30 {
			word = (word << 1) | uint32(bits[w*30+b])
		}
		words[w] = word
	}
	return words
}

```

And now we can unpack the words and see what's going on !

```go
case SyncCollecting:
{
	actualBit := rawBit

	// Flip all bits if inverted
	if state.IsInverted {
		actualBit = rawBit ^ 1
	}

	state.BitBuffer[state.BitIndex] = actualBit
	state.BitIndex++

	if state.BitIndex >= 300 {

		// TODO : Need to recheck preamble thoroughly so we don't desynchronize

		rawWords := SliceBitsToWords(state.BitBuffer)

		bus.Publish(events.Event{
			Timestamp: time.Now(),
			PRN:       prn,
			Type:      events.EventFrameAcquired,
			Message:   fmt.Sprintf("Subframe acquired - Words : %s", fmt.Sprint(rawWords)),
			Data:      rawWords,
		})

		state.BitIndex = 0
	} else {
		// Failed to decode (false preamble match), fallback to preamble search
		//state.SyncState = SyncSearchingPreamble
		//state.ShiftRegister = 0
		//state.BitIndex = 0
	}
}
```

In the shell we can now have something great that looks like some data.

```shell
go build -o bin/gps-decoder cmd/gps-decoder/main.go
./bin/gps-decoder
[PRN 20] ACQUIRED: Signal acquired (SNR: 8.62)
[PRN 15] ACQUIRED: Signal acquired (SNR: 9.74)
[PRN 14] ACQUIRED: Signal acquired (SNR: 8.57)
[PRN 05] ACQUIRED: Signal acquired (SNR: 8.35)
[PRN 22] ACQUIRED: Signal acquired (SNR: 8.05)

--- PROGRESS: 5.0 seconds processed ---
[PRN 30] ACQUIRED: Signal acquired (SNR: 9.10)
[PRN 23] ACQUIRED: Signal acquired (SNR: 8.70)

--- PROGRESS: 10.0 seconds processed ---
[PRN 21] ACQUIRED: Signal acquired (SNR: 8.59)
[PRN 21] PREAMBLE_FOUND: Preamble found (Inverted: true)
[PRN 21] SUBFRAME_ACQUIRED: Subframe acquired - Words : [584581120 221188 524288 0 536870912 0 0 0 0 0]
[PRN 21] SUBFRAME_ACQUIRED: Subframe acquired - Words : [0 0 0 0 0 0 0 0 0 0]
[PRN 21] SUBFRAME_ACQUIRED: Subframe acquired - Words : [0 0 10752 35919880 128 0 0 40 125894672 526392]
[PRN 21] SUBFRAME_ACQUIRED: Subframe acquired - Words : [252413827 1042155277 633442400 403689392 14386 29120 131590 568517627 1073739775 1073741823]
[PRN 21] SUBFRAME_ACQUIRED: Subframe acquired - Words : [1073741823 1073733623 99832192 130023423 1073741823 1073741823 1073741823 1073741823 1073741823 1073741823]
[PRN 21] SUBFRAME_ACQUIRED: Subframe acquired - Words : [1073741823 1073741823 1073741823 1073741823 939490816 0 0 0 0 0]
[PRN 21] SUBFRAME_ACQUIRED: Subframe acquired - Words : [2 131072 0 16777272 253681535 797700095 905904128 0 14711783 544227408]
[PRN 21] SUBFRAME_ACQUIRED: Subframe acquired - Words : [273678336 0 0 0 0 0 0 1 1051134 742408192]
[PRN 21] SUBFRAME_ACQUIRED: Subframe acquired - Words : [4 268435456 0 4 0 0 100675583 536870775 1073741783 1073217535]
[PRN 21] SUBFRAME_ACQUIRED: Subframe acquired - Words : [603979765 1073725920 66575 872415231 983436863 905838589 1068220369 72642932 272629760 65536]
[PRN 21] SUBFRAME_ACQUIRED: Subframe acquired - Words : [0 0 0 0 33504 41943040 536870912 66016 942677919 859734014]
```

We will use the Hamming parity check (as specified in IS-GPS-200) to verify whether the gathered data is authentic or just noise from a false preamble match.
To decode a subframe, we also need to persist the last two parity bits from the preceding word ($D_{29}^*$ and $D_{30}^*$) across subframe boundaries:

```go
type NavDataState struct {
	...
	BitBuffer  [300]uint8
	BitIndex   int
	LastD29    uint32 // Last 29th bit
	LastD30    uint32 // Last 30th bit
}
```

Then in our `SyncCollecting` case we can after 300 bit were collected, send the words for decoding.

```go
if state.BitIndex >= 300 {

	rawWords := SliceBitsToWords(state.BitBuffer)

	...

	subframe, ok := DecodeSubframe(prn, rawWords, state.LastD29, state.LastD30)

	if ok {
		state.LastD29 = (rawWords[9] >> 1) & 1
		state.LastD30 = rawWords[9] & 1

		bus.Publish(events.Event{
			Timestamp: time.Now(),
			PRN:       prn,
			Type:      events.EventSubframeDecoded,
			Message:   fmt.Sprintf("Subframe decoded"),
			Data:      subframe,
		})

		state.BitIndex = 0
	} else {
		// Failed to decode (false preamble match), fallback to preamble search
		state.SyncState = SyncSearchingPreamble
		state.ShiftRegister = 0
		state.BitIndex = 0
	}
}
```

And the `DecodeSubframe` function is simple.It iterates through each word to try and extract the data.

Initially, I decided to focus only on **TLM** and **HOW** words. However, I still check the whole chain of words because we need those last two parity bits to facilitate the check later. The only issue is the first frame: we don't know the initial `D29` and `D30` yet, so we leave them at zero. Also, a basic struct will store the subframe data for now.

```go
package gps

import "fmt"

type Subframe struct {
	PRN       int
	rawWords  [10]uint32
	dataWords [10]uint32
}

func DecodeSubframe(prn int, rawWords [10]uint32, d29Prev, d30Prev uint32) (Subframe, bool) {

	var dataWords [10]uint32

	fullSubframeOk := true

	d29 := d29Prev
	d30 := d30Prev

	// TLM
	dataTLM, okTLM, nextD29, nextD30 := CheckAndDecodeWord(rawWords[0], d29, d30)

	preamble := uint8((dataTLM >> 16) & 0xFF)

	if preamble != 0x8B || !okTLM {
		return Subframe{}, false
	}

	dataWords[0] = dataTLM
	d29 = nextD29
	d30 = nextD30

	// HOW
	dataHOW, okHOW, nextD29, nextD30 := CheckAndDecodeWord(rawWords[1], d29, d30)

	if !okHOW {
		return Subframe{}, false
	}

	dataWords[1] = dataHOW
	d29 = nextD29
	d30 = nextD30

	for w := 2; w < 10; w++ {
		data, ok, nextD29, nextD30 := CheckAndDecodeWord(rawWords[w], d29, d30)
		if !ok {
			fullSubframeOk = false
		}
		dataWords[w] = data
		d29 = nextD29
		d30 = nextD30
	}

	if fullSubframeOk {

		fmt.Println("################################")
		fmt.Println(fmt.Sprint(dataWords))
		fmt.Println("################################")

		return Subframe{
			PRN:       prn,
			dataWords: dataWords,
			rawWords:  rawWords,
		}, true
	}

	return Subframe{}, false
}

```

This gives us a mixed output. I'm not convinced it's working perfectly yet, because we should have MUCH MOOOOOOOOOOOORE decoded subframes given the time span.

```shell
go build -o bin/gps-decoder cmd/gps-decoder/main.go
./bin/gps-decoder
[PRN 05] ACQUIRED: Signal acquired (SNR: 8.73)
[PRN 20] ACQUIRED: Signal acquired (SNR: 9.40)

--- PROGRESS: 5.0 seconds processed ---
[PRN 14] ACQUIRED: Signal acquired (SNR: 8.99)
[PRN 15] ACQUIRED: Signal acquired (SNR: 12.25)
[PRN 22] ACQUIRED: Signal acquired (SNR: 8.01)
[PRN 22] PREAMBLE_FOUND: Preamble found (Inverted: true)
[PRN 22] SUBFRAME_ACQUIRED: Subframe acquired - Words : [585937509 604244987 1072689151 1073145987 1041207302 196743 1006858367 33548543 1073741823 1073741648]
[PRN 22] PREAMBLE_FOUND: Preamble found (Inverted: false)
[PRN 23] ACQUIRED: Signal acquired (SNR: 8.32)
[PRN 22] SUBFRAME_ACQUIRED: Subframe acquired - Words : [583107585 14699576 6307968 188562951 1049329664 0 0 2610177 1062493440 650772480]
[PRN 22] PREAMBLE_FOUND: Preamble found (Inverted: true)
[PRN 22] SUBFRAME_ACQUIRED: Subframe acquired - Words : [586153983 1073741823 1061681152 1 0 0 0 0 0 2]
[PRN 22] PREAMBLE_FOUND: Preamble found (Inverted: false)
[PRN 22] SUBFRAME_ACQUIRED: Subframe acquired - Words : [584663039 1073723345 16 5243096 16384 2488875 1040187392 0 0 0]

--- PROGRESS: 10.0 seconds processed ---

....

--- PROGRESS: 55.0 seconds processed ---

--- PROGRESS: 60.0 seconds processed ---
```

Since `D29` and `D30` are binary, we can easily cover all possible cases: `(0,0), (0,1), (1,0), (1,1)`

We will wrap the subframe decoding to handle all possible combinations:

```go
func DecodeSubframe(prn int, rawWords [10]uint32, d29Prev, d30Prev uint32) (Subframe, bool) {

	// Try all combinations for (D29*, D30*) of the previous word.
	candidates := [][2]uint32{
		{d29Prev, d30Prev},
		{0, 0},
		{0, 1},
		{1, 0},
		{1, 1},
	}

	for _, candidate := range candidates {
		d29 := candidate[0]
		d30 := candidate[1]

		// TLM Word (Word 1)
		dataTLM, okTLM, nextD29, nextD30 := CheckAndDecodeWord(rawWords[0], d29, d30)
	
		...
	}

	return Subframe{}, false
}

```

But it's not enough because we don't have enough subframes

```shell
go build -o bin/gps-decoder cmd/gps-decoder/main.go
./bin/gps-decoder
[PRN 14] ACQUIRED: Signal acquired (SNR: 9.72)
[PRN 22] ACQUIRED: Signal acquired (SNR: 9.49)
[PRN 15] ACQUIRED: Signal acquired (SNR: 11.11)
[PRN 30] ACQUIRED: Signal acquired (SNR: 8.24)
[PRN 20] ACQUIRED: Signal acquired (SNR: 9.48)

--- PROGRESS: 5.0 seconds processed ---
[PRN 23] ACQUIRED: Signal acquired (SNR: 8.81)
[PRN 21] ACQUIRED: Signal acquired (SNR: 8.29)

--- PROGRESS: 10.0 seconds processed ---

--- PROGRESS: 15.0 seconds processed ---
[PRN 21] PREAMBLE_FOUND: Preamble found (Inverted: false)
[PRN 21] SUBFRAME_ACQUIRED: Subframe acquired - Words : [587200823 1004535807 1073741823 1073741823 1073741823 1073741823 1073741823 1073741823 1073741823 1073741823]

--- PROGRESS: 20.0 seconds processed ---
[PRN 21] PREAMBLE_FOUND: Preamble found (Inverted: true)
[PRN 21] SUBFRAME_ACQUIRED: Subframe acquired - Words : [585164984 195117055 1073741823 1073741823 1073741823 1073741823 1073741823 1073741823 1073741823 1073741823]

--- PROGRESS: 25.0 seconds processed ---

--- PROGRESS: 30.0 seconds processed ---
```

### The need for sync

As we saw above, we weren't getting consistent subframe decodes. In our preliminary runs, the output was non-deterministic. Sometimes we would decode ten valid words, sometimes only two, even when running on the exact same generated signal file (`gpssim.bin`).

After much research, I found that the root cause comes down to bit timing.
The duration of a single GPS navigation data bit is exactly **20 C/A code periods (20 ms)**. Because navigation data is BPSK-modulated, the sign of the `I` (In-Phase) output stays constant during a bit (positive for `0`, negative for `1`) and only flips at the boundary between two distinct bits.

If we log the raw 1 ms prompt `I` values from `PRN 15`, this 20 ms block structure becomes immediately visible :

```go
func ProcessNavigationData(prn int, I float64, state *NavDataState, bus *events.Bus, store *NavStore) {
	if prn == 15 {
		fmt.Printf("%f\n", I)
	}
	// ...
}
```

```shell
[PRN 15] ACQUIRED: Signal acquired (SNR: 11.46)
-19907.070506 
-13118.402718 
-11168.202478 
... (~20 ms of negative values)
-27521.468126 <---
-27249.710455 <---
-26652.456936 <---
-25109.537702 
11635.140792 
26563.435441 <---
27512.942297 <---
27361.552929 <--- 
... (~20 ms of positive values)
28290.740227 
26222.106823 
-13018.470368 
-24859.224244 
-28314.324201 
...
```

Looking at the logs above, you can see large blocks of `+27000` and `-27000`. If we start accumulating those while a transition is happening, these blocks cancel each other out (basic math), turning a strong satellite signal into pure noise and instantly failing parity checks.

To fix this, we need a **Bit Synchronizer**. While interface specifications (like IS-GPS-200) only define the signal structure, real-world receiver implementations such as the open-source [GNSS-SDR](https://github.com/gnss-sdr/gnss-sdr) project (see [`bit_synchronizer.cc`](https://github.com/gnss-sdr/gnss-sdr/blob/main/src/algorithms/tracking/libs/bit_synchronizer.cc)) and other [articles](https://www.ion.org/publications/abstract.cfm?articleID=6803) rely on a **histogram-based transition search**:

1. **Training window** : We observe incoming 1 ms chunks for 1 second (1000 ms) right after signal acquisition.
2. **Slot tracking** : Each 1 ms step corresponds to an index within the 20 ms period: `slot = millisecond % 20`.
3. **Transition detection** : Whenever the sign of `I` flips compared to `I-1`, we increment the corresponding slot counter: `histogram[slot]++`.
4. **Locking the boundary** : Because data bit transitions only ever happen on the true boundary, the true slot will accumulate a massive peak. Once a single slot accounts for more than 40% of all detected transitions, we lock onto it as the bit boundary offset.

So this is our new `bit_sync.go`

```go
package gps

type BitSync struct {
	Histogram    [20]int // Transition counter for each slot (0 to 19 ms)
	LastSign     int     // Previous chunk sign (+1 or -1)
	SampleCount  int     // Number of milliseconds observed
	IsSynced     bool    // True when the boundary is locked
	BoundarySlot int     // Optimal slot identified (0 to 19)s
}

func (bitSync *BitSync) ProcessSample(I float64) (isBoundary bool) {

	currentSign := 1

	if I < 0 {
		currentSign = -1
	}

	slot := bitSync.SampleCount % 20

	// Sign transition detection (polarity inversions)
	if bitSync.SampleCount > 0 && currentSign != bitSync.LastSign {
		bitSync.Histogram[slot]++
	}

	bitSync.LastSign = currentSign
	bitSync.SampleCount++

	// Training phase (1000 ms = 1 second)
	if !bitSync.IsSynced {

		if bitSync.SampleCount >= 1000 {

			var bestSlot = 0
			var maxCount = 0
			var totalCount = 0

			for slot, count := range bitSync.Histogram {

				totalCount += count

				if count > maxCount {
					maxCount = count
					bestSlot = slot
				}
			}

			// The peak must represent more than 40% of the transitions
			if totalCount > 10 && float64(maxCount)/float64(totalCount) > 0.40 {
				bitSync.BoundarySlot = bestSlot
				bitSync.IsSynced = true
			} else {
				// Too much noise so we start again
				bitSync.Histogram = [20]int{}
				bitSync.SampleCount = 0
			}
		}
		return false
	}

	// We are synchronized
	return slot == bitSync.BoundarySlot
}
```

And the implementation in the `ProcessNavigationData` function :

```go
func ProcessNavigationData(prn int, I float64, state *NavDataState, bus *events.Bus, store *NavStore) {

	// While we are waiting for the bit sync, we don't start accumulating
	if !state.BitSync.IsSynced {
		state.BitSync.ProcessSample(I)
		state.Accumulator = 0.0
		return
	}

	// Once we are synchronized, we start accumulating 20ms
	state.Accumulator += I

	// If it's not the end of the 20ms, we wait for the next chunk
	if !state.BitSync.ProcessSample(I) {
		return
	}

	// We are at the end of the 20ms, make a decision on the bit
	rawBit := uint8(0)
	if state.Accumulator < 0 {
		rawBit = 1
	}

	// Reset for the next bit
	state.Accumulator = 0.0
	
	switch state.SyncState {
	case SyncSearchingPreamble:	
	...
}
```

Finally, we have more data to process now

```shell
go build -o bin/gps-decoder cmd/gps-decoder/main.go
./bin/gps-decoder
[PRN 05] ACQUIRED: Signal acquired (SNR: 8.73)
[PRN 15] ACQUIRED: Signal acquired (SNR: 10.31)

--- PROGRESS: 5.0 seconds processed ---
[PRN 23] ACQUIRED: Signal acquired (SNR: 8.42)
[PRN 15] PREAMBLE_FOUND: Preamble found (Inverted: false)
[PRN 20] ACQUIRED: Signal acquired (SNR: 11.89)
[PRN 22] ACQUIRED: Signal acquired (SNR: 9.74)
[PRN 14] ACQUIRED: Signal acquired (SNR: 8.26)
[PRN 05] PREAMBLE_FOUND: Preamble found (Inverted: true)
[PRN 30] ACQUIRED: Signal acquired (SNR: 8.05)
[PRN 14] PREAMBLE_FOUND: Preamble found (Inverted: true)

--- PROGRESS: 10.0 seconds processed ---
[PRN 15] SUBFRAME_ACQUIRED: Subframe acquired - Words : [584111438 316812288 4776196 196131849 927402871 930119878 50328915 933612412 225453850 556779818]
[PRN 15] PREAMBLE_FOUND: Preamble found (Inverted: false)
[PRN 05] SUBFRAME_ACQUIRED: Subframe acquired - Words : [583008274 235946732 205586089 885190712 169101917 1059487575 188874660 97052784 58273635 896794616]
[PRN 05] SUBFRAME_DECODED: Subframe decoded
[PRN 14] SUBFRAME_ACQUIRED: Subframe acquired - Words : [583495275 12515743 585959892 1010652459 885107159 734348800 454123520 38209585 748682591 964275470]

--- PROGRESS: 15.0 seconds processed ---
[PRN 14] PREAMBLE_FOUND: Preamble found (Inverted: true)
[PRN 21] ACQUIRED: Signal acquired (SNR: 8.12)
[PRN 15] SUBFRAME_ACQUIRED: Subframe acquired - Words : [583008274 235955044 1071851688 277148735 112224 465897316 148475748 644557077 1613649 876508788]
[PRN 15] SUBFRAME_DECODED: Subframe decoded
[PRN 05] SUBFRAME_ACQUIRED: Subframe acquired - Words : [583008274 235955044 1073340182 849296473 1062424 1033304782 93540016 80479950 1072347376 205839248]
[PRN 05] SUBFRAME_DECODED: Subframe decoded

--- PROGRESS: 20.0 seconds processed ---
[PRN 14] SUBFRAME_ACQUIRED: Subframe acquired - Words : [584507638 79830720 91959191 820181026 805307534 69281054 25175871 804511742 808447743 1073741823]
[PRN 15] SUBFRAME_ACQUIRED: Subframe acquired - Words : [583008274 235963540 503709852 1069535103 1052819387 1073741823 1073741823 1067918326 77742566 75497596]
[PRN 15] SUBFRAME_DECODED: Subframe decoded
[PRN 05] SUBFRAME_ACQUIRED: Subframe acquired - Words : [583008274 235963540 503709852 1069535103 1052819387 1073741823 1073741823 1067918326 77742566 75497596]
[PRN 05] SUBFRAME_DECODED: Subframe decoded
[PRN 14] PREAMBLE_FOUND: Preamble found (Inverted: true)
```

### What time is it ?

According to the official `IS-GPS-200N` documentation, the TLM and HOW words are defined like this:

![image-9.png](./attachments/image-9.png)

As you can see, the first word of every synchronized subframe is `583008274` (**TLM**). In 30-bit binary, it is `10001011 00000000000000 0 0 010010`:

- **Preamble (bits 1–8)**: `10001011` -> `0x8B`
- **Telemetry Message (bits 9–22)**: `00000000000000`
- **Integrity Flag (bit 23)**: `0`
- **Reserved Bit (bit 24)**: `0`
- **Parity (bits 25–30)**: `010010`

![image-10.png](./attachments/image-10.png)

Now let's inspect the second word (**HOW**). At 35s on `PRN 15`, we receive `235979032` (binary: `001110000100001100000100 111000`):

- **TOW Count (bits 1–17)** : `00111000010000110` -> `28806`
    - In GPS time, each TOW count unit represents 6 seconds (one subframe duration).
    - `TOW (seconds) = 28806 x 6 = 172836 s` (Tuesday 00:00:36 UTC).
- **Alert Flag (bit 18)** : `0` (Nominal data quality).
- **Anti-Spoof Flag (bit 19)** : `0` (Standard civilian mode).
- **Subframe ID (bits 20–22)** : `001`
- **Parity Solve (bits 23–24)** : `00`
- **Parity (bits 25–30)** : `111000`

![image-12.png](./attachments/image-12.png)
![image-13.png](./attachments/image-13.png)

Since the Subframe ID is `001`, we are inside **Subframe 1**. The third word (`Word 3`) gives us the current **GPS Week Number**.

Just for fun, let's decode the week number and compare it to [part 2](https://dayio.dev/posts/decoding-gps-signals-with-go-part-2/#:~:text=26%204%2028%200%200%200.0%20is%20the%20timestamp%20for%20April%2028%2C%202026%2C%20at%2000%3A00%3A00) of this blog post series. In the **RINEX** file, we had a timestamp of April 28, 2026, at 00:00:00.

At 35s on `PRN 15`, the raw word 3 is `386138120`. After parity decoding, the 24-bit data payload is `0x5C1000` (`0101110000 01 0000 000000 00`):

![image-14.png](./attachments/image-14.png)
![image-15.png](./attachments/image-15.png)

According to IS-GPS-200, the first 10 bits of Word 3 represent the **GPS Week Number** (modulo 1024) : **Week Number (bits 1–10)** : `0101110000` (binary) = **368** in decimal.

Because the 10 bit week counter [rolls over every 1024 weeks](https://en.wikipedia.org/wiki/GPS_week_number_rollover) (~19.6 years), we are currently in Epoch 2 (which began in April 2019)

`Total GPS Weeks = (2 x 1024) + 368 = 2416 weeks`

And 2416 weeks since *January 5, 1980* is the week of April 26 to May 2 of 2026. Now if we add `172836s` to `April 26, 2026, at 00:00:00` we get

![image-16.png](./attachments/image-16.png)
![image-17.png](./attachments/image-17.png)

Only 36 seconds after the beginning of the RINEX file that we used to generate our GPS data file. We can now confirm that our algorithm is working.

BTW it's hell of a way just to have a clock... ha ha ha !

### Implementing TOW & Subframe ID Decoding

Now that we understand how the 24-bit payload of the HOW word is structured, let's update our Go data structures to extract the **TOW Count** and **Subframe ID** automatically

```go
type Subframe struct {
	PRN        int
	SubframeID int
	TOWCount   uint32
	TOW        float64
	RawWords   [10]uint32
	DataWords  [10]uint32
}

...

func DecodeHOW(dataHOW uint32) (subframeID int, towCount uint32, towSeconds float64) {
	// Bits 1..17 (17 MSBs of 24-bit payload) -> TOW Count
	towCount = (dataHOW >> 7) & 0x1FFFF

	// Bits 20..22 (3 bits, payload bits 4..2) -> Subframe ID (1 to 5)
	subframeID = int((dataHOW >> 2) & 0x07)

	// In GPS navigation messages, each TOW count represents 6.0 seconds
	towSeconds = float64(towCount) * 6.0

	return subframeID, towCount, towSeconds
}
```

To display timestamps in our event logs, we can convert the raw TOW seconds (elapsed since Sunday 00:00:00 GPS time) into a clean calendar string with this simple helper `gps/utils/tow.go`

```go
package utils

import "fmt"

const secsInMinute = 60
const secsInHour = secsInMinute * 60
const secsInDay = secsInHour * 24
const daysInWeek = 7

var gpsDays = [7]string{
	"Sunday", "Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday",
}

func FormatTOW(towSeconds float64) string {
	totalSec := int(towSeconds)

	dayIdx := (totalSec / secsInDay) % daysInWeek
	daySec := totalSec % secsInDay

	hours := daySec / secsInHour
	minutes := (daySec % secsInHour) / secsInMinute
	seconds := daySec % secsInMinute

	return fmt.Sprintf("%s %02d:%02d:%02d UTC", gpsDays[dayIdx], hours, minutes, seconds)
}
```

And update our event bus notification in `navigation_data.go`

```go
bus.Publish(events.Event{
	Timestamp: time.Now(),
	PRN:       prn,
	Type:      events.EventSubframeDecoded,
	Message:   fmt.Sprintf("Subframe %d decoded - TOW: %.0fs (%s)", subframe.SubframeID, subframe.TOW, utils.FormatTOW(subframe.TOW)),
	Data:      subframe,
})
```

Running the decoder now streams realtime and synchronized atomic (yeah) timestamps across our 32 channels

```shell
--- PROGRESS: 5.0 seconds processed ---

--- PROGRESS: 10.0 seconds processed ---
[PRN 05] SUBFRAME_DECODED: Subframe 2 decoded - TOW: 172812s (Tuesday 00:00:12 UTC)

--- PROGRESS: 15.0 seconds processed ---
[PRN 15] SUBFRAME_DECODED: Subframe 3 decoded - TOW: 172818s (Tuesday 00:00:18 UTC)
[PRN 05] SUBFRAME_DECODED: Subframe 3 decoded - TOW: 172818s (Tuesday 00:00:18 UTC)

--- PROGRESS: 20.0 seconds processed ---
[PRN 15] SUBFRAME_DECODED: Subframe 4 decoded - TOW: 172824s (Tuesday 00:00:24 UTC)

--- PROGRESS: 25.0 seconds processed ---
[PRN 05] SUBFRAME_DECODED: Subframe 4 decoded - TOW: 172824s (Tuesday 00:00:24 UTC)

--- PROGRESS: 30.0 seconds processed ---
[PRN 15] SUBFRAME_DECODED: Subframe 5 decoded - TOW: 172830s (Tuesday 00:00:30 UTC)
[PRN 05] SUBFRAME_DECODED: Subframe 5 decoded - TOW: 172830s (Tuesday 00:00:30 UTC)
[PRN 14] SUBFRAME_DECODED: Subframe 5 decoded - TOW: 172830s (Tuesday 00:00:30 UTC)

--- PROGRESS: 35.0 seconds processed ---
[PRN 05] SUBFRAME_DECODED: Subframe 1 decoded - TOW: 172836s (Tuesday 00:00:36 UTC)
[PRN 15] SUBFRAME_DECODED: Subframe 1 decoded - TOW: 172836s (Tuesday 00:00:36 UTC)
[PRN 14] SUBFRAME_DECODED: Subframe 1 decoded - TOW: 172836s (Tuesday 00:00:36 UTC)
```

Combined with our decoded **GPS Week Number** (Week 2416), our receiver has successfully recovered the exact atomic date and time **Tuesday, April 28, 2026, at 00:00:36 UTC** !

In the next, and maybe final, article, we will try to locate ourselves. But as this involves a lot of physics and math especially with ephemeris data... I may use an external library for the calculations, as I'm neither a mathematician nor a physicist.

All the code of this article is available on my [GitHub repo](https://github.com/dayio/gps-decoder)
