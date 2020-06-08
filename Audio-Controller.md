# AudioController
A struct used to manage the audio that should be played through the machine. The volume initializes at 64 (50% of max volume)

# Contents
- Methods
  - [.close](#close)
  - [.play_track](#play_track)
  - [.stop_track](#stop_track)
  - [.volume_up](#volume_up)
  - [.volume_down](#volume_down)
  - [.toggle_mute](#toggle_mute)

# Methods

## .close(...)
### Declaration
```rust
pub fn close(&mut self)
```
### Description
Wraps the `close_audio()` method on the `sdl2::mixer` module

<br/>

## .play_track(...)
### Declaration
```rust
pub fn play_track(&mut self, track_index: u8, number_of_repeats: i32)
```
### Description
Plays the track that was loaded at index `track_index` and repeats the track as specified in `number_of_repeats`

<br/>

## .stop_track(...)
### Declaration
```rust
pub fn stop_track(&mut self, track_index: u8)
```
### Description
Stops all channels playing the track that was loaded at index `track_index`

<br/>

## .volume_up(...)
### Declaration
```rust
pub fn volume_up(&mut self)
```
### Description
Increases the volume by a value of 1; the volume does not change if the volume is already at it's maximum value of 128

<br/>

## .volume_down(...)
### Declaration
```rust
pub fn volume_down(&mut self)
```
### Description
Decreases the volume by a value of 1; the volume does not change if the volume is already 0

<br/>

## .toggle_mute(...)
### Declaration
```rust
pub fn toggle_mute(&mut self)
```
### Description
Mutes the volume if it is not already muted, otherwise the audio is unmuted