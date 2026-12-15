# Sunkanmi Oluwadare

**Security Research | Complex Systems | AI Safety**

University of Cincinnati

I study how the structure and interactions of complex systems determine their security and privacy guarantees. My research combines network science, mathematical modeling, source code analysis, empirical measurements and computational experiments.

My work on anonymity networks examines how local relay selection rules give rise to global network structure and how that structure constrains anonymity. I am extending this research perspective toward the safety of interacting AI agents, with a particular interest in the relationship between communication, collective capabilities and systemic risk.

## Research interests

* **Science of security:** Formal and empirical characterization of security guarantees in complex and distributed systems.
* **Multiagent AI safety:** How communication, coordination and network topology influence collective capabilities, emergent behavior and systemic risks.
* **AI capability evaluation:** Measuring security reasoning and determining whether individual model evaluations adequately characterize the capabilities and risks of interacting agents.
* **Privacy and anonymity:** Structural privacy guarantees, adversarial observability and the limits of anonymity in communication networks.

## Selected research

### Anonymity networks: modeling, measurement and security guarantees

[Research repository](https://github.com/Secure-Hes/Tor-Measurement-Analysis) · [Research preprint](https://doi.org/10.22541/au.176193738.82435320/v1)

My research investigates the connection between Tor's circuit construction mechanism and its emergent network topology. The approach connects implementation rules to mathematical network models, empirical circuit measurements and the analysis of structural anonymity.

The public research artifacts include aggregated measurements from three measurement environments and scripts for analyzing relay selection and concentration.

**Selected research presentations**

* **From TOR to ORB28: Towards Formal Anonymity Guarantees.** Poster, IEEE Symposium on Security and Privacy, 2026. [Conference program](https://www.ieee-security.org/TC/SP2026/posters.html).
* **From Live Measurements to Formal Models: A Comprehensive View of Tor and Anonymity Network Security.** IEEE ComSoc Research Days, September 2026. [Event program](https://events.vtools.ieee.org/m/579746).

### AI security evaluation

[Research repository](https://github.com/Secure-Hes/AI-Security-Benchmarks)

**[Distributed Disclosure under Partial Information](https://github.com/Secure-Hes/AI-Security-Benchmarks/tree/main/benchmarks/distributed-disclosure)**

An exact computational benchmark for constrained communication, global role activation and confidentiality in systems of interacting agents. It examines how communication schedules and correlated hidden histories affect the synthesis of optimal evidence disclosure policies subject to persistent authorization and privacy constraints.

The development corpus includes 37 synthetic ledgers and three communication schedules. The public participant environment and independent practice checker are separate from the complete evaluator package. Archived local validation passed all 37 ledgers, with 24 independently certified schedule optima in the eight additional cases. These are computational validation results rather than measurements of frontier AI model performance. The earlier public development corpus is not an unseen evaluation set.

**[Transactional Authorization Consistency](https://github.com/Secure-Hes/AI-Security-Benchmarks/tree/main/benchmarks/transactional-authorization-consistency)**

A computational benchmark for atomic authorization under partially observed transaction histories. The 32 held out ledgers span three communication schedules and test whether globally optimized policies preserve actual permissions, generation consistency, confidential permit histories and persistent authorization constraints.

**[Adaptive Privacy Filters](https://github.com/Secure-Hes/AI-Security-Benchmarks/tree/main/benchmarks/adaptive-privacy-filters)**

A benchmark for exact transcript privacy and utility optimization under adaptive adversarial requests. The 47 held out inputs examine directed privacy profiles, conditional response policies, and coupled mechanism settings across multiple histories.

All three benchmarks provide public participant environments, worked practice examples and independent practice verification. The complete evaluator packages are maintained outside the current public participant directories. For controlled evaluations, agents receive only the participant environment; previously published material is treated as development data rather than unseen evidence.

[Additional security conformance benchmarks](https://github.com/Secure-Hes/AI-Security-Benchmarks/tree/main/benchmarks/tls-dns-identity)

## Research direction: security and risk in agent networks

A central question motivating my research is whether the safety properties of individual AI agents are sufficient to characterize the safety of a system in which those agents communicate and coordinate.

I am interested in investigating:

1. How communication topology and information sharing change the capabilities of a population of agents relative to isolated agents.
2. Under what conditions aggregate capabilities and correlated failures make assessments based on individual agents insufficient.
3. How constraints on communication, authorization and oversight influence the security guarantees of an interacting system.

A prospective experimental approach is to compare isolated and interacting agents under controlled computational budgets, vary communication structures, and measure collective task performance, policy compliance and the effect of oversight. The objective is to establish when interaction changes system behavior beyond what can be predicted from component evaluations.

This direction connects my background in network science and security to emerging questions in [multiagent AI safety](https://deepmind.google/blog/investing-in-multi-agent-ai-safety-research/) and [frontier capability assessment](https://deepmind.google/frontier-safety/).
