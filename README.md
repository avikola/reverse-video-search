# Reverse Video Search

Given an input query video, scan and analyse a database of videos, and list the videos that match, while showing the match percentages for different criteria.

* Extract Audio/Video Semantics
    * Colour - Extract dominant colours for every frame and collate info.
    * Motion - Metric to compute motion statistics.
    * Sound - Quantitative assessment computed with threshold levels and frequencies per audio segment.

* UI
    * Displays match percentages for the different semantics.
    * Plays query clip + matching database videos.
    * Visual descriptor to show area of match.


## Result

![Result GIF](results/result.gif)


## Built with

* Java, with Swing for the UI and `javax.sound.sampled` for audio.
* The musicg library for audio fingerprint comparison.
* Entry point: `reverse_video_search.player` (the `Main-Class` in the manifest).

<br/>

<p align="center"><i>In Collaboration with Michael Cappuccio & Weichen Yao</i></p>
