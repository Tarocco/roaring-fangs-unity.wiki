## Audio Envelope Follower
Listens to either an audio source or what the scene audio listener hears and integrates the signal using a combination of modes and methods.
### Incremental Buffering
The audio `ChannelBuffer` is overwritten every frame (in `Update`), and the circular buffer `IncrementalBuffer` is updated with the samples since the previous update.
### Buffer Striding
Samples in the `ChannelBuffer` can be integrated before being added to the `IncrementalBuffer` using one of several stride modes (see `EStrideMode`). Striding will write fewer samples into the `IncrementalBuffer` and optionally read fewer samples from the `ChannelBuffer` depending on the stride mode. This allows the use of a smaller `IncrementalBuffer` to record a downsampled version of the audio signal that is still a suitable sample rate for the application, allowing longer envelopes and no cost to performance (see the `BufferStride` property).
### Signal Integration
In a gist: `Audio Source/Listener > Channel Buffer > Striding > Incremental Buffer > Envelope Follower > Level (Output)`
#### Modes
Integration is performed at two stages: striding and envelope following.

Striding can integrate the `ChannelBuffer` in one of the following modes: `Skip`, `Maximum`, and `Average`

The envelope follower can integrate the `IncrementalBuffer` in one of the following modes: `Maximum` and `Integrate`

**TODO: Explanation of each integration method**
#### Curve
The envelope follower curve (`IntegrationCurve`) defines the function to integrate (convolution) with the processed audio signal (`IncrementalBuffer`). 

### TL;DR
- Set your audio source (or just leave it for the scene's audio listener)
- Pick which audio channel you want to use
- Adjust input/output gains as necessary
- Set your stride and follower modes
- Define your integration curve
- Set your buffer stride (higher makes a longer integration time)
- Set your incremental buffer size
- Adjust the channel buffer size as necessary

Read the envelope follower's `Level` property and you're all set! :rabbit: 