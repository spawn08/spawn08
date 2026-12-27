![Amarsingh Thakur · Software engineer in Mumbai, India · AI systems and developer tools](assets/mumbai.webp)

I’m **Amarsingh**, a software engineer in Mumbai with over a decade of experience. I build **agent runtimes and coding tools** in Go.

Here’s a distributed systems problem I keep coming back to: an agent opens a pull request, then crashes before it records the result. **How do you resume the run without opening a duplicate?**

## Open source

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/spawn08/chronos"><img src="assets/chronos.webp" width="100%" alt="Chronos — agent runtime"></a>
      <h3><a href="https://github.com/spawn08/chronos">Chronos</a></h3>
      <p>A Go framework for long-running agents. Save a checkpoint, inspect a failed run, or replay it from an earlier step.</p>
      <a href="https://spawn08.github.io/chronos/guides/durable-execution">Durable execution →</a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/spawn08/chronos-code"><img src="assets/chronos-code.webp" width="100%" alt="Chronos Code — coding agent"></a>
      <h3><a href="https://github.com/spawn08/chronos-code">Chronos Code</a></h3>
      <p>A coding agent built on Chronos. Explore a codebase, delegate work and resume a session from the terminal.</p>
      <a href="https://spawn08.github.io/chronos-code/agent-loop">The agent loop →</a>
    </td>
  </tr>
</table>

## Field guides

I learn by building small examples and writing down what they teach me.

| Guide | Start with a question |
| :--- | :--- |
| [**Agentic AI Interview Kit**](https://spawn08.github.io/agentic-ai-interview-kit/) | [How do you measure whether an agent got better?](https://spawn08.github.io/agentic-ai-interview-kit/implementations/evaluation-harness) |
| [**LLMBase**](https://spawn08.github.io/llmbase/) | [What does a transformer cache between tokens?](https://spawn08.github.io/llmbase/04_inference/kv_cache/) |
| [**System Design**](https://spawn08.github.io/system-design-interview/) | [How do you enforce a rate limit across servers?](https://spawn08.github.io/system-design-interview/software_system_design/rate_limiter/) |
| [**Algorithms**](https://spawn08.github.io/ds-algo-interview/) | [How does a sliding window find the longest substring without repeats?](https://spawn08.github.io/ds-algo-interview/#/problem/longest-substring-no-repeat) |

---

**Did an agent get stuck or repeat a step?** I’d love a small example I can replay. Share it in [Chronos](https://github.com/spawn08/chronos/issues) or [Chronos Code](https://github.com/spawn08/chronos-code/issues).
