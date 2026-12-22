<img src="assets/banner.jpg" width="100%" alt="Reading old manuscripts with AI. The history of Spain and the world, checked against the original pages. Behind the title, a page of 16th-century Spanish handwriting.">

I'm Anxo, a fourth-year Intelligent Systems Engineering student in Spain. I use AI to search digitised archives, read old handwriting and test what the books say against the original documents.

[Portfolio](https://jgsops.dev)　·　[X](https://x.com/jgsops)　·　[Research](#research)　·　[How I work](#how-i-work)　·　[Software](#software)

## Research

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jgs/paquime-huracan-1722"><img src="assets/paquime.jpg" width="100%" alt="Handwritten page with the words “yo los vi de siete sobrados” highlighted. 1566, “Seven storeys high”."></a>
<h3>A witness at Paquimé</h3>
<p>A 16th-century account book in Seville holds two pages by someone who travelled with Francisco de Ibarra to northern Mexico. The writer saw buildings “seven storeys” high and names the city of <em>Patime</em>, almost certainly Paquimé. I have found no earlier edition or citation of the text.</p>
<p><a href="https://github.com/jgs/paquime-huracan-1722"><strong>Report and video</strong></a>　·　<a href="https://github.com/jgs/paquime-huracan-1722/blob/main/paquime/transcripcion.md">Transcription</a></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jgs/paquime-huracan-1722/tree/main/huracan-1722"><img src="assets/hurricane.jpg" width="100%" alt="Handwritten page with the date 25 October 1722 highlighted. 1722, Two disasters, one storm?"></a>
<h3>The great wind of 1722</h3>
<p>On 25 October a hurricane struck Tenerife. The next morning, 1,300 km away, a violent storm tore through the Algarve and Huelva. Letters, gazettes and a Dutch warship's log suggest they were the same storm. My estimate is 75–80%.</p>
<p><a href="https://github.com/jgs/paquime-huracan-1722/blob/main/huracan-1722/informe.md"><strong>Report</strong></a>　·　<a href="https://github.com/jgs/paquime-huracan-1722/blob/main/huracan-1722/transcripciones.md">Original texts</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jgs/agadir-1731"><img src="assets/agadir.jpg" width="100%" alt="Gazeta de Lisboa, 10 May 1731, with the words “fourteen days of storm” highlighted in Portuguese. 1731, Earthquake or storm?"></a>
<h3>The Agadir earthquake of 1731</h3>
<p>Catalogues list an earthquake that destroyed Agadir, Morocco. A letter written there that February describes fourteen days of storm, half the city in ruins and every ship in port lost. It mentions no tremor. I put the chance that the earthquake was really this storm at 85%.</p>
<p><a href="https://github.com/jgs/agadir-1731"><strong>Report</strong></a>　·　<a href="https://github.com/jgs/agadir-1731/blob/main/transcripciones.md">Original texts</a></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jgs/kushan-coins-khyber-32"><img src="assets/kushan.jpg" width="100%" alt="Drawing of a crescent moon and a sun in overlapping circles. 2nd century, The Moon and the Sun."></a>
<h3>The Moon and the Sun on a Kushan coin</h3>
<p>A published catalogue groups three gold coins of King Huvishka under one warrior type. I identified the reverse in photograph 32 as Mao and Miiro, the Moon and the Sun. <a href="https://github.com/jgs/kushan-coins-khyber-32#which-coin-is-different">Joe Cribb agrees with that identification</a>.</p>
<p><a href="https://github.com/jgs/kushan-coins-khyber-32/blob/main/Kushan-study.pdf"><strong>17-page study</strong></a>　·　<a href="https://github.com/jgs/kushan-coins-khyber-32/blob/main/EVIDENCE.md">Evidence</a></p>
</td>
</tr>
</table>

**A correction in Oxford's Bactrian corpus.** Two contracts in the Invisible East Digital Corpus shared an identical 108-character line that fitted only one of them. I reported it, and the team corrected line 3′ of [DOC 5](https://www.invisible-east.org/corpus/24/). You can compare it with [DOC 116](https://www.invisible-east.org/corpus/4/). Nicholas Sims-Williams had already published the correct reading.

<sub>The repositories on Spanish history are written in Spanish, each with a summary in English.</sub>

## How I work

1. **Search.** AI agents go through digitised manuscripts, gazettes and ships' logs, looking for passages that modern studies don't mention.
2. **Read.** Every key passage is transcribed from the image of the original page, keeping the old spelling.
3. **Try to break it.** I look for earlier publications and rival explanations, and ask a second AI model to argue against the result.
4. **Publish everything.** Each study includes its sources and data, what is still uncertain and what could prove it wrong.

The searching, reading and translating are done largely by AI, mainly Claude. The percentages are my own estimates, and **no specialist has yet reviewed the three studies on 1566, 1722 and 1731**. If you know a source I missed, please open an issue in that repository.

## Software

| Area | Projects |
|:---|:---|
| Computer vision | [BarPath AI](https://github.com/jgs/barpath-ai) traces barbell paths through a lift. [Squat Judge](https://github.com/jgs/Squat-Judge) measures movement from calibrated video of squats, bench presses and deadlifts. |
| Movement analysis | [Gemelo Sentadilla](https://github.com/jgs/gemelo-sentadilla) models the athlete and bar to estimate reps in reserve. [Romtrack](https://github.com/jgs/Romtrack) tracks movement in the browser using on-device pose estimation. |
| AI safety | [AI Safety Visuals](https://github.com/jgs/ai-safety-visuals) explains model evaluation, monitoring and perception failures with diagrams and references. |

I work mainly with **Python, FastAPI, TypeScript and Next.js**.

---

*Reality is the final benchmark.*

![Profile views](https://komarev.com/ghpvc/?username=jgs&label=profile%20views&color=123739&style=flat)

<sub>Manuscript images: Biblioteca de la Universidad de Sevilla, [A 331/144](https://archive.org/details/A331144) and [A 331/252](https://archive.org/details/A331252), public domain. *Gazeta de Lisboa*, 10 May 1731, public domain. Cropped, with highlights added.</sub>
