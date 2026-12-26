# Sunkanmi Oluwadare

**Security & Privacy Research | Autonomous and Distributed Systems**

University of Cincinnati

I am a security and privacy researcher examining how autonomous and distributed systems interact, how adversarial behavior compromises their security guarantees, and how those guarantees can be formally established and empirically validated.

## Research question

> How can we establish and empirically validate security and privacy guarantees in networks of autonomous, interacting AI agents operating under partial information and delegated authority?

My research combines network science, mathematical modeling, source code analysis, empirical measurements and controlled computational experiments. My work on anonymity networks examines how local relay selection rules give rise to global network structure and how that structure constrains anonymity. I am extending this approach to understand how communication, coordination and delegated decisions shape the security and privacy guarantees of interacting AI agents.

## Research interests

* **Security guarantees in autonomous and distributed systems** under incomplete information, distributed state and delegated authority.
* **Communication and coordination in AI agent networks**, including how network structure shapes collective capabilities, correlated failures and systemic risk.
* **Privacy under adaptive interaction**, especially what a sequence of messages can reveal about protected information.
* **AI capability evaluation** through controlled experiments that test how agents respond to uncertainty and limits on their authority.
* **Privacy and anonymity networks**, with a focus on how network structure and an adversary’s observations limit anonymity.

## Selected research

### [Evaluating security reasoning in frontier AI agents](https://github.com/Secure-Hes/AI-Security-Benchmarks)

I develop and use benchmarks to evaluate how AI agents act under uncertainty. A system can protect confidential records by withholding everything, but how much could it safely release? In my policy benchmarks, an agent writes a program that must find the best achievable outcome within explicit security and privacy constraints. This lets me distinguish unsafe decisions from unnecessary restrictions on legitimate work.

**[Distributed Disclosure under Partial Information (DDPI)](https://github.com/Secure-Hes/AI-Security-Benchmarks/tree/main/benchmarks/distributed-disclosure)**

I developed DDPI to evaluate how frontier AI agents reason about authorization and confidentiality under partial information. A timeline and a device record may each be safe to release separately. Together, they can reveal a protected link between a device and an event. By varying which reports a coordinator sees before asking a question, I can measure how the timing of communication affects the cost of safe disclosure.

**[Transactional Authorization Consistency](https://github.com/Secure-Hes/AI-Security-Benchmarks/tree/main/benchmarks/transactional-authorization-consistency)**

A coordinator can receive the same reports whether an earlier transaction consumed a permit or left it available. I designed this benchmark to test whether an agent can determine when an entire update is safe to commit. Every decision must respect record versions, permissions and prior approvals in all histories consistent with the reports. Transaction fees and the cost of deferred work make excess caution measurable.

**[Adaptive Privacy Filters](https://github.com/Secure-Hes/AI-Security-Benchmarks/tree/main/benchmarks/adaptive-privacy-filters)**

An analyst can use each answer to choose the next question. I designed this benchmark to test whether an agent can account for what the entire exchange reveals. I measure utility under ordinary requests and privacy loss under the most revealing strategy available to the analyst. This separates the value a service provides to legitimate users from the privacy risk posed by adaptive requests.

**[TLS DNS Identity Matching](https://github.com/Secure-Hes/AI-Security-Benchmarks/tree/main/benchmarks/tls-dns-identity)**

I use pairs of nearly identical service names to evaluate whether a model applies certificate identity rules consistently. Adding a single DNS label can change the correct decision. Scoring false acceptances and false rejections separately reveals where the model would trust the wrong service or block a valid match.

### Anonymity networks: modeling, measurement and security guarantees

[Research repository](https://github.com/Secure-Hes/Tor-Measurement-Analysis) · [Research preprint](https://doi.org/10.22541/au.176193738.82435320/v1)

My research investigates the connection between Tor's circuit construction mechanism and its emergent network topology. The approach connects implementation rules to mathematical network models, empirical circuit measurements and the analysis of structural anonymity.

The public research artifacts include aggregated measurements from three measurement environments and scripts for analyzing relay selection and concentration.

**Selected research presentations**

* **From TOR to ORB28: Towards Formal Anonymity Guarantees.** Poster, IEEE Symposium on Security and Privacy, 2026. [Conference program](https://www.ieee-security.org/TC/SP2026/posters.html).
* **From Live Measurements to Formal Models: A Comprehensive View of Tor and Anonymity Network Security.** IEEE ComSoc Research Days, September 2026. [Event program](https://events.vtools.ieee.org/m/579746).

## Research questions for agent networks

1. How do communication topology, information sharing and partial observability affect what a network of agents can know, decide and safely accomplish?
2. Under what conditions do delegated authority and interdependent decisions preserve or violate security guarantees across the network, even when individual actions appear valid?
3. How do adaptive exchanges and correlated information disclosures influence the privacy guarantees of an interacting system?
4. How can formal models and controlled empirical evaluations establish when guarantees at the level of individual agents extend to the network, and when they fail?
5. Can a rule acquire perceived legitimacy through repeated communication among autonomous agents, even when its original source possesses no authority to establish it?

I plan to compare individual agents and networks of agents on the same tasks with the same total computing budget. By varying who can communicate, what each agent can observe and which actions each agent can authorize, I can test when interaction changes task performance, policy compliance or privacy loss.

This direction connects my background in network science and security to emerging questions in [multiagent AI safety](https://deepmind.google/blog/investing-in-multi-agent-ai-safety-research/) and [frontier capability assessment](https://deepmind.google/frontier-safety/).
