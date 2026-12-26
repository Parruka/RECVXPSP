<p align="center"><img src="docs/banner.jpg" alt="Code: Veronica X, the PS2 game, now on a real PSP" width="100%"></p>

<h1 align="center">Resident Evil Code: Veronica X on the PSP</h1>

<p align="center"><b>Rockfort Island, in your pocket.</b><br>The whole PS2 game, running directly on the PSP. No emulator. Bring your own disc.</p>

<p align="center">
<a href="#what-you-get">What you get</a> ·
<a href="#will-it-run-on-my-psp">My PSP</a> ·
<a href="#how-to-install-it">Install</a> ·
<a href="https://github.com/Parruka/RECVXPSP/releases">Download</a> ·
<a href="CHANGELOG.md">What's new</a> ·
<a href="https://github.com/Parruka/RECVXPSP/issues/new/choose">Report a problem</a>
</p>

| Around 30 fps | 18 movies | 2.1 GB |
|:---:|:---:|:---:|
| in the game | all of them play | on the memory card |

I made this port with the help of [Claude](https://claude.com), Anthropic's AI. The game's code was converted to run directly on the PSP, with a new graphics part written for it.

> [!IMPORTANT]
> **You need your own original disc: the American PS2 version, code SLUS-20184.** None of the disc's files are on this page. Rooms, pictures, sounds and movies all come from your own disc. The European disc (SLES-50306) does not work.

## What you get

- **Smooth play.** Around 30 fps. The slowest spot I measured still ran at 26.
- **The full sound.** Music, voices and effects, with the room echo of the PS2.
- **All 18 movies.**
- **Saves**, in the PSP's own save folder.
- **Sleep mode.** Stop in the middle and go on later.
- **A new options menu.** Press **SELECT + START** in the game: narrower side bars, movie size, fps counter, glow on the Proofs, echo, enemy shadows, pictures with **L**, and back to the title screen.

## Will it run on my PSP?

You need a PSP with [ARK-4](https://github.com/PSP-Archive/ARK-4), [ARK-5](https://github.com/PSP-Arkfive/ARK-5) or PRO-C (on firmware 6.60 or 6.61). I play it on ARK-4. Other players have it running on ARK-5 and on 6.61 PRO-C. On 6.60, PRO-C2 was only tested in an emulator.

| PSP | Does it work? |
|---|---|
| PSP-3000 | **Yes**, tested |
| PSP-2000 | **Yes**, two players have it running |
| PSP Go | Not tested. The game must be on a memory card, not in the internal storage |
| PSP Street | Not tested |
| PSP-1000 | No, it has too little memory |

## How to install it

**You need:** an `.iso` image made from your disc, a Windows PC, 2.1 GB free on the memory card, and **RECV PSP Maker**, the Windows program that does the work.

> [!NOTE]
> **[Download RECV PSP Maker from Releases](https://github.com/Parruka/RECVXPSP/releases)**

1. Connect the PSP to the PC by USB and turn on **USB Connection** on the PSP.
2. Open the Maker. It starts in English and has nine other languages in the list.
3. Choose your `.iso` image.
4. Choose the PSP as the place for the game.
5. Press **Create** and wait until it is done. Don't unplug the PSP.
6. Unplug the USB cable and start the game from the PSP's **Game** menu.

### Questions

Click a question to open the answer.

<details>
<summary><b>How do I make an .iso from my disc?</b></summary>

A PC with a DVD drive and a program like ImgBurn can make it. The code SLUS-20184 is printed on the disc and on the box.

</details>

<details>
<summary><b>What does the Maker do?</b></summary>

It checks that the disc is the right one, copies the data, converts the movies for the PSP and checks the result. It writes only to the game's folder on the memory card. It never touches the PSP's internal memory.

You can also choose a folder on the PC and copy the `RECV` folder into `PSP\GAME` later.

</details>

<details>
<summary><b>Windows says it does not know the program</b></summary>

That can happen, because the program is not signed.

</details>

<details>
<summary><b>The game doesn't start, or it crashes</b></summary>

Keep the game in `PSP\GAME\RECV`. This version doesn't start from another folder. A newer version will change that.

Turn off your plugins and try again. They take memory that the game needs. Overclocking is not needed.

If that doesn't help, [tell me about it](https://github.com/Parruka/RECVXPSP/issues/new/choose).

</details>

## Updating

Open the new Maker, choose the PSP and press **Update**. It takes seconds, needs no disc image and leaves your saves alone. The version is at the top of the Maker's window.

## The road to 1.0

- **Now: beta 0.7.** I have played about half of the story so far. Every room loads on the PSP, but the second half still has to be played.
- **1.0** comes when I have finished the whole game on it.

**You can help.** If your PSP is not a 3000, tell me whether the game starts, has sound and wakes up well from sleep.

## Found a problem?

[Open an issue](https://github.com/Parruka/RECVXPSP/issues/new/choose) (you need a free GitHub account). Tell me which room it was in and what you were doing. Two things help a lot:

- the file `log.txt` from the folder `PSP\GAME\RECV`
- a picture of the bad spot

**The game can take the picture for you.** Press **SELECT + START** and turn on **L saves picture**. It is off at first. Then press **L** when you see the problem: the game saves a picture and marks the moment in `log.txt`. The pictures are in the same folder, with names like `shot_12345.ppm`. Put them in a `.zip` before you attach them. A photo of the screen is fine too.

Please don't attach the game, your disc image or your save.

## Credits

- [recvx-decomp](https://github.com/AshfordFamily/recvx-decomp), the decompiled PS2 code that this port builds on.
- [mcidclan](https://github.com/mcidclan), whose samples show how to start the PSP's second processor.
- [ARK-4](https://github.com/PSP-Archive/ARK-4), [PSPSDK](https://github.com/pspdev/pspsdk) and [FFmpeg](https://ffmpeg.org).

The licences of these parts are in [LICENSES.txt](LICENSES.txt). The Maker also puts that file in the game's folder. The picture at the top was made with AI for this page. It is not from the game.

---

This is a free fan project with no connection to Capcom or Sony. *Resident Evil* and *Code: Veronica* belong to Capcom. I don't share disc images, so please don't ask for them.
