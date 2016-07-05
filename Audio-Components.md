## Audio Envelope Follower
Listens to either an audio source or what the scene audio listener hears and integrates the signal using a combination of modes and methods.
### Features

### Incremental Buffering
The audio `ChannelBuffer` is overwritten every frame (in `Update`), and the circular buffer `IncrementalBuffer` is updated with the samples since the previous update.
### Buffer Striding
Samples in the `ChannelBuffer` can be integrated before being added to the `IncrementalBuffer` using one of several stride modes (see `EStrideMode`). This allows the use of a smaller `IncrementalBuffer` to record a downsampled version of the audio signal that is still a suitable sample rate for the application, allowing longer envelopes and no cost to performance.
### Integration Methods
Integration is performed at two stages: striding and envelope following.
Striding can integrate the `ChannelBuffer` in one of the following modes: `Skip`, `Maximum`, and `Average`
The envelope follower can integrate the `IncrementalBuffer` in one of the following modes: `Maximum` and `Integrate`
###### Standard
Integrates over the incremental buffer 