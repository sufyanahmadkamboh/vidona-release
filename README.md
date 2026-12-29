<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/clipona-logo-white.png">
    <img src="images/clipona-logo-black.png" alt="Clipona" width="360">
  </picture>
</p>

<p align="center"><b>Turn long videos into ready-to-post short clips, on your own computer.</b></p>

Clipona takes a long video (a podcast, an interview, a stream) and helps you turn it into vertical clips for TikTok, YouTube Shorts and Instagram Reels. AI finds the moments worth clipping, you choose the ones you want, and Clipona frames, captions and edits them.

## Download

**[Download the latest version from the Releases page](https://github.com/sufyanahmadkamboh/vidona-release/releases/latest)**: `Clipona-Setup-<version>.exe` for Windows, `Clipona-<version>-mac.dmg` for a Mac (beta). Or get it from the website: **[clipona.com](https://clipona.com)**.

Clipona was called Vidona until December 2026.

This repository only holds the installer. The source code is private.

## What it does

1. **Import** a long video, pick your brand and the clip length, and press one button: Clipona writes down the words and finds the clips. Choose "Make the best 5" and it also frames the best five and makes the finished videos by itself. It transcribes with the included AI (fast, paid with your credits), with your own Deepgram key, or with Whisper on your PC (free; one click downloads it). English and eight other languages, Urdu among them.
2. **Find clips.** AI reads the transcript and suggests the best moments, with the reason for each one. Every clip it finds is on the list, the ones most likely to hook viewers and keep them watching first, and you can say what to look for. Each clip starts on its first real line and ends on its punchline. You approve, trim and title them, or select a part of the video yourself; drag any clip's start and end.
3. **Frame in 9:16.** Each clip is framed on your PC, one person at a time, whoever is speaking; or choose two people, three, or the whole picture. Clipona recognises each person as it frames each clip (or through the whole video, when you ask): drag or zoom the picture once, and that framing is used wherever they show, in every clip of the project, until you reset it. Split a shot at the playhead to give each part its own layout, person and framing, or merge it with the next one. Don't like how one clip is framed? Reframe shows it another way at each press.
4. **Edit.** Take words out of the text and they are gone from the clip; one button removes the ums and uhs. Each clip is drawn in one template for the whole clip, chosen for your brand: a rounded box with the title on top, set to fit the space above the box with its lines broken where the phrase allows, and the captions on one line under it, in 36 templates, with one box or two (plain and neon looks, a notebook, a comic, a retro TV, a cassette, a record, a newspaper, a chat and more), a big picture made for the phone, a profile with your account's picture and name, or full screen (the default): the picture fills the screen, one person alone at full width with the head never cut (drag it up or down to set its height), two or three people in a split screen, with the captions placed for each frame (under a wide picture, below the speaker's chin, on the line of a split) and the title on the cover. Every template has ready-made colours, and Brands shows it with a real person, the title and moving captions; once you have framed a clip, the person is from your own video. A new brand takes three questions. While you frame and edit, you can see the clip with TikTok's, YouTube Shorts' or Instagram's buttons over it. The title comes in seventeen styles, chosen by picture, and you drag it to its place for the whole brand or for one clip. The picture stays as it was filmed, unless you turn on mirroring for a brand or a clip; covers are never mirrored. Captions in 68 styles, chosen from a gallery whose cards play as you point at them (eleven made for podcasts, big and set tight; words built as they are said, a small phrase with the word it lands on big below it, little words small and big words in capitals, a highlighter on the spoken word, glow, bold capitals, outline, one word at a time, script and typewriter; and fourteen that mix: one big word among small ones, a second line in handwriting, an underline or a bar that grows with the voice, words on stickers, letters in the picture's opposite colours), in the style's colours, one of five ready-made colour sets, or a caption colour and bold word colour of your own, silence removal, music ducked under the voice, your watermark and credit line are free and without AI. An AI edit plan adds title options, key words and stock B-roll every 7–8 seconds, right to the end of the clip, chosen after the AI has looked at small previews of it, and you can change things in plain words. Any B-roll can be replaced with a clip or a picture of your own, moved or made longer by dragging it, and you can add your own without a plan. Every cut gets a gentle transition (a soft crossfade unless you choose dip to black, soft zoom, soft flash or none, and its length), which you can take off any one cut, and you can add sound effects from your library or your own files and drag them anywhere. If you prefer more motion, the Lively style adds animated graphics on frosted glass, punch-in zooms, an opening title and sound effects.
5. **Export** finished clips one by one, or all in one go with a paid plan (not open yet), with their caption files, covers (the best moment, the speaker big with the title right under the chin; each clip's last frame is its cover) and post text for TikTok, YouTube Shorts and Instagram Reels (title, caption and hashtags, written to each platform's rules, with no credits), ready to paste, in a text file named after your brand. A calendar holds the day and time of each post and reminds you; you post it yourself. Urdu clips are written in Urdu script or Roman Urdu, as you choose for each brand.

## Requirements

- Windows 10 or 11, 64-bit; or a Mac with Apple silicon (M1 or later) and macOS 14 or later.
- A Google account to sign in. Your first 10 projects are free, with 100 AI credits, enough for about an hour of podcast; editing and exporting them costs nothing.
- About 650 MB of disk space for the app, plus room for your projects.
- Optional: your own API keys. Anthropic for AI clip finding, edit plans and post text (its Quality mode needs your own key), Deepgram for fast transcription, Pexels or Pixabay for stock B-roll. Steps with your own keys take no credits. Transcribing, finding clips and planning edits also have a free option that runs on your PC, and Clipona shows the credits or the cost before anything runs.

## Installing

1. Download `Clipona-Setup-<version>.exe` from [Releases](https://github.com/sufyanahmadkamboh/vidona-release/releases/latest) and run it.
2. By default it installs for your Windows user only (no administrator rights needed); the installer also offers to install it for everyone on the PC. It adds Start menu and desktop shortcuts.

On a Mac: open the `.dmg`, drag Clipona to Applications, and the first time choose **Open Anyway** in System Settings → Privacy & Security.

This early version is signed with a test certificate, not a commercial one. Windows SmartScreen may therefore show "Windows protected your PC" or "Unknown publisher". If you trust this download, choose **More info** and then **Run anyway**. Each release lists the installer's SHA-256 checksum, so you can check the file you downloaded:

```powershell
Get-FileHash .\Clipona-Setup-0.19.4.exe -Algorithm SHA256
```

To update, download the newest installer and run it. Your projects and settings are kept.

## Privacy

- Your videos stay on your PC.
- If you use the included AI, the video's sound and the words an AI step needs pass through Clipona's server to Deepgram and Anthropic. The sound and the transcript are deleted from the server once your Clipona has the text (within about a day if something goes wrong), and AI answers after a day.
- If you use your own Deepgram key, the video's sound is sent straight to Deepgram to be transcribed. With Whisper on your PC, nothing leaves your computer.
- AI steps send text, only when you ask for them: the transcript for clip finding, a clip's words for edit plans, post text and Ask AI, and an Urdu transcript's words to write them in Roman Urdu, to the AI service you choose. Stock B-roll searches send a few keywords to Pexels or Pixabay, and small previews of what they find go to the AI service, never pictures from your own video.
- Signing in and starting a project tell Clipona's server who you are, the length of the video and whether the project worked. With your own keys or free AI, its title, sound and words never reach the server; its picture never does. See the [privacy policy](https://clipona.com/privacy).
- API keys are encrypted by your system on your computer, never shown again and never written to logs.
- Crash records stay on your PC. Nothing is uploaded automatically.

---

Copyright © 2026 Sufyan Ahmad. All rights reserved.
