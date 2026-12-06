<img src="assets/header.svg" width="100%" alt="Abdullah Alsalem (عبدالله السالم). I build AI agents that listen, speak and fix code.">

<p align="center">
  I build AI agents that do real work: a voice receptionist that books appointments in Saudi Arabic,<br>
  a code auditor that proves its own fixes, and the evaluations that keep them both honest.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/abdullahnalsalem"><img src="assets/contact.svg" width="300" alt="Let's connect on LinkedIn"></a>
</p>

<br>

<a href="https://github.com/Abdullah-0101/lahja"><img src="assets/card-lahja.svg" width="100%" alt="Lahja (لهجة): a real-time voice receptionist that books dental appointments in Saudi Arabic."></a>

<details>
<summary><b>Press to talk</b> &nbsp;·&nbsp; a sample call with Lahja</summary>
<br>

| | Said | Means |
|:--|--:|:--|
| **Caller** | أبي موعد تنظيف مع دكتورة سارة | I'd like a cleaning with Dr. Sara |
| **Lahja** | لحظة أشيك لك… أقرب موعد الاثنين أربع ونص العصر. أحجزه لك؟ | One moment… The earliest is Monday at 4:30 pm. Shall I book it? |
| **Caller** | لا، الخميس أحسن | No, Thursday is better |
| **Lahja** | تنظيف مع دكتورة سارة، الخميس أربع ونص العصر. أأكد؟ | A cleaning with Dr. Sara, Thursday at 4:30 pm. Shall I confirm? |
| **Caller** | إيه | Yes |
| **Lahja** | تم، موعدك مؤكد | Done, you're booked |

<sub>Nothing is saved until the caller agrees to the exact read-back. The clinic and its doctors are made up.</sub>

</details>

<a href="https://github.com/Abdullah-0101/Mirsad"><img src="assets/card-mirsad.svg" width="100%" alt="Mirsad (مرصاد): a multi-agent code auditor that writes the fix, proves it in a sandbox and waits for approval."></a>

<details>
<summary><b>Watch Mirsad fix a bug</b> &nbsp;·&nbsp; a run from its own demo</summary>
<br>

```text
audit     HIGH  add() subtracts instead of adding        calculator.py:6
patch     attempt 2 of 4
```

```diff
  def add(a: int, b: int) -> int:
-     return a - b
+     return a + b
```

```text
sandbox   all tests passed (2 passed) in 1.3s
gate      waiting for your approval before touching the code
```

</details>

<a href="https://github.com/Abdullah-0101/NeuralNotes"><img src="assets/card-neuralnotes.svg" width="100%" alt="NeuralNotes: turns notes and textbook photos into quizzes, flashcards and mind maps, in Arabic or English."></a>

<p align="right"><sub>Try NeuralNotes live at <a href="https://neural-notes-eight.vercel.app">neural-notes-eight.vercel.app</a></sub></p>

<img src="assets/toolbelt.svg" width="100%" alt="Toolbelt: Python, JavaScript, Claude, OpenAI, Gemini, Ollama, LangGraph, LangChain, FastAPI, WebSockets, Azure Speech, Docker, GitHub Actions, pytest and more.">

<img src="assets/footer.svg" width="100%" alt="Thanks for stopping by. شكراً لزيارتك">
