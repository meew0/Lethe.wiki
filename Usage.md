# Usage
Lethe may be complicated to install, but it's quite simple to use. Lethe is triggered by specific commands and usually allows slight typos, as long as the command is reasonably uniquely identified. You use a command by writing `@BotName commandname arguments` in chat, where `BotName` is the name of the bot Lethe is running on, `commandname` is the name of the command and `arguments` are the arguments to the command, separated by spaces. In this guide, I will designate arguments to commands using square brackets.

## Basic usage
#### Joining a voice channel
`@BotName init [channel-name]` will make Lethe join a specified voice channel. The channel name has to be exact (it's case sensitive). If no channel name is specified, it will join the first one it finds (usually `General`). **It will also bind Lethe to the text channel in which this command was run - any commands other than `init` and `destroy` will not work anywhere else.**

#### Queueing a video based on ID
`@BotName yt [video ID]` will queue a video to be played. `video ID` should be a YouTube video ID - if the URL of the video is https://youtube.com/watch?v=dQw4w9WgXcQ, the video ID would be `dQw4w9WgXcQ`.

#### Searching YouTube for a video
`@BotName yq [search term]` will search YouTube for the specified search term and then queue the first video in the results.

#### Viewing the queue
`@BotName list` will show the videos currently in the queue ordered by when they were added, or if there are too many to fit into a Discord message, it will show the first ones that can fit into one.

## Advanced usage
#### Leaving a voice channel
`@BotName destroy` will end all playback, clear the queue and leave the voice channel.

#### Saving a video under a name
`@BotName save [video ID] [name]` will save the specified video under the specified name. The specified name can then be used in place of the video ID when using the `@BotName yt` command.

#### Viewing saved videos
`@BotName list saved` will show all videos that are saved and their respective names. If the list is too long for a Discord message, it will save the list to Hastebin and use that.

#### Queueing videos in a playlist
`@BotName playlist [playlist ID]` will queue a maximum of 50 videos from the specified playlist. If the playlist is smaller than 50 videos, it will be queued in its entirety. Be aware that this command might take a couple seconds to execute - don't be impatient!

#### Shuffling the videos in the queue
`@BotName shuffle` will shuffle all videos currently queued.

#### Replaying a video
`@BotName replay` will replay the currently played video, or if none is currently being played, the one that was last played.

#### Skipping a video
`@BotName next` will end playback of the current video and skip to the next one in the queue.

## Utilities
#### Viewing the link to the currently playing video
`@BotName link` will create a YouTube link to the video currently being played so it can be viewed in the browser (or in Discord's inline viewer).

#### Showing the current time of the video playing
`@BotName time` will show how long the video is and how much of it has been played yet.

#### Viewing Lethe version info
`@BotName info` will show what version Lethe is currently on and will post a link to this repository.

## Tips and Tricks
#### `current` and `last`
In the `@BotName yt` and `@BotName save` commands, the aliases `current` and `last` can be used for the currently playing video and the last played one, respectively.