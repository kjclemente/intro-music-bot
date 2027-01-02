# Discord Intro Music Bot

## Project description

The purpose of this project is to develop a Discord bot that allows users to have their own intro music played as they enter a voice channel. Users will be able to select music from a library of audio clips provided by the bot or upload their own audio files through a companion website, which they will be able to sign into using their Discord account.

Users will be able to specify when in the audio the intro music should begin, when they should enter the voice channel, and when the music should end. Two bots will play the intro music simultaneously, one in the private waiting voice channel and the other in the voice channel the user intends to join. This will allow the user to hear the beginning of their intro music before entering the voice channel while also allowing those already in the destination channel to hear the entire introduction. At the specified point in the audio, the user will be moved from the private waiting voice channel to the destination channel.

Server administrators will be able to place restrictions on who can use intro music, which voice channels it can be played in, how frequently it can be played, and how long it can last. They will also be able to specify which voice channels require someone already in the channel to approve the intro music before it can be played.

## Core features

### Discord bot

- Use two bots to coordinate the music played in the private waiting voice channel with the music played in the voice channel the user intends to join.
- Allow users to specify the three points in the audio at which playback begins, the user is moved, and playback ends.
- Use one private waiting voice channel per server. Access to this channel will be restricted to the user whose intro music is being played and the necessary bots.
- Provide a library of appropriately licensed intro music for which the three timestamps have already been set, so that users do not have to visit the website to use the bot.
- Allow users to browse, select, and preview their intro music through Discord commands and menus.

### Companion website

- Allow users to sign in using Discord OAuth2.
- Allow users to upload, preview, select, edit, and delete audio files in their personal library.
- Allow users to specify the three timestamps, ensuring that they are within the duration of the audio file and in the correct order.
- Indicate whether an uploaded audio file is still being processed or whether an error occurred during processing.
- Allow server administrators to manage access restrictions, voice channel settings, approval requirements, duration limits, and cooldowns.

### Restrictions on intro music

- Allow administrators to disable intro music for an entire server, including the ability to stop playback in an emergency.
- Allow administrators to restrict access to intro music based on individual users or Discord roles through the use of allowlists and blocklists.
- Allow administrators to whitelist or blacklist voice channels in which intro music can be played.
- Allow administrators to specify the maximum duration of an introduction.
- Allow administrators to specify which voice channels require someone already in the channel to approve the intro music. Only eligible members who are currently in the channel will be able to approve or deny the request. Requests that are not responded to within a certain amount of time will expire.
- Allow administrators to restrict how often intro music can be played by an individual user or within the server as a whole.
- Initially, only one introduction will be able to take place at a time within a server. If another user requests intro music during this time, their request will be placed in a queue, from which it can expire or be cancelled.
- Ensure that making multiple requests at the same time does not allow users to bypass cooldowns or cause conflicting introductions to take place.

### Audio processing and storage

- Support common audio file formats, such as MP3, WAV, FLAC, and Ogg.
- Convert uploaded audio files on the server using FFmpeg so that they are all encoded in Opus at a sample rate of 48 kHz. The bitrate and file container to be used will be determined through testing.
- Normalize the loudness of audio files and limit their peaks so that some users' intro music is not considerably louder than that of others and does not become distorted.
- Store audio files in Cloudflare R2 and information about the files in PostgreSQL.
- Remove temporary uploads and audio files that have been deleted or are no longer needed.
- Use audio provided by users or audio that is appropriately licensed for use by the bot. The bot will not retrieve music from YouTube.

### Security and reliability

- Ensure that users can only access their own uploaded audio files and that only authorized users can change server settings.
- Place limits on the size and duration of uploaded files, the number of files and amount of storage available to each user, and how frequently files can be uploaded.
- Ensure that uploaded files contain valid audio before making them available for use. Place limits on the amount of time, CPU, and memory that FFmpeg can use when processing a file so that malformed or excessively demanding files do not affect the rest of the application.
- Prevent command spam, unauthorized approvals, and attempts to bypass cooldowns.
- Handle cases in which an introduction is interrupted or fails to complete, ensuring that the bots and private waiting voice channel are available for subsequent introductions and that the channel's permissions are reset.
- Keep records of errors and whether introductions were completed successfully so that problems can be identified and resolved. Voice conversations will not be recorded.
- Test the restrictions on intro music, the handling of simultaneous requests, audio processing, failure handling, and synchronized audio playback.

## Additional features

- Display the waveform of an audio file on the website so that users can select the three timestamps visually rather than having to enter them manually.
- Provide a setup wizard to make it easier for administrators to configure the bot for their server.
- Allow administrators to rotate access to intro music among users so that each user has an opportunity to use it.
- Provide a dashboard for viewing usage statistics and information about the performance of the bot.
- Improve the timing of the two bots by accounting for the delay that occurs when a user is moved between voice channels.
- Allow multiple introductions to take place simultaneously in different voice channels within the same server, provided that sufficient additional bot voice connections can be made available.
- Maintain separate queues for different destination voice channels and determine the order in which queued introductions should take place.

## Technology stack

### Application technologies

| Component | Technology |
| --- | --- |
| Language and runtime | TypeScript, Node.js |
| Discord integration | discord.js, @discordjs/voice |
| Website and web backend | Next.js, React |
| Authentication | Auth.js, Discord OAuth2 |
| Runtime validation | Zod |
| Structured logging | Pino |
| Database | PostgreSQL |
| Database access and migrations | Drizzle ORM, Drizzle Kit |
| Audio inspection and processing | FFprobe, FFmpeg |
| Audio encoding | Opus |
| Object storage | Cloudflare R2 |
| Deployment | Docker, Docker Compose, Linux VPS |

### Development tooling

| Component | Technology |
| --- | --- |
| Package management and monorepo | pnpm workspaces |
| Linting | ESLint |
| Formatting | Prettier |
| Automated testing | Vitest |
| Version control | Git, GitHub |
| Commit convention | Conventional Commits |
| CI/CD | GitHub Actions |

## Architecture

- **Website (Next.js):** Allows users to sign in, upload audio, and manage their intro music. It also allows administrators to configure the bot for their server.
- **Discord service (Node.js):** Runs both bots and handles requests to play intro music, approvals, voice channel movement, and audio playback.
- **Audio worker (Node.js and FFmpeg):** Converts and normalizes uploaded audio files on the server.
- **PostgreSQL:** Stores user and server settings, information about audio files, and records of introductions.
- **Cloudflare R2:** Stores audio files for use by both bots.
