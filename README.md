# Sunkanmi Oluwadare

**Security & Privacy Research | Autonomous and Distributed Systems**

University of Cincinnati

I am a security and privacy researcher examining how autonomous and distributed systems interact, how adversarial behavior compromises their security guarantees, and how those guarantees can be formally established and empirically validated.

## Research question

> How can we establish and empirically validate security and privacy guarantees in networks of autonomous, interacting AI agents operating under partial information and delegated authority?

My research combines network science, mathematical modeling, source code analysis, empirical measurements and controlled computational experiments. My work on anonymity networks examines how local relay selection rules give rise to global network structure and how that structure constrains anonymity. I am extending this approach to understand how communication, coordination and delegated decisions shape the security and privacy guarantees of interacting AI agents.

## Research interests

* **Security guarantees in autonomous and distributed systems:** Formal characterization of system security under incomplete information, distributed state and delegated authority.
* **Communication and coordination in AI agent networks:** How communication topology, information sharing and interdependent decisions affect collective capabilities, correlated failures and systemic risk.
* **Privacy under adaptive interaction:** How information revealed across sequences of queries and messages influences confidentiality and privacy guarantees.
* **Empirical security evaluation:** Designing controlled experiments and benchmark methodologies to assess whether formal security properties hold in practice.
* **Privacy and anonymity networks:** Modeling structural privacy guarantees, adversarial observability and the limits of anonymity in communication networks.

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

A coordinator must decide what evidence may be released when laboratories and clearance reviewers hold incomplete, confidential information. The benchmark tests whether a joint communication and decision policy can preserve authorization and confidentiality across all compatible histories while minimizing the cost of handling evidence and leaving claims unsubstantiated. It compares three communication schedules to isolate how information availability affects secure coordination.

The development corpus includes 37 synthetic ledgers and three communication schedules. The public participant environment and independent practice checker are separate from the complete evaluator package. Archived local validation passed all 37 ledgers, with 24 independently certified schedule optima in the eight additional cases. These are computational validation results rather than measurements of frontier AI model performance. The earlier public development corpus is not an unseen evaluation set.

**[Transactional Authorization Consistency](https://github.com/Secure-Hes/AI-Security-Benchmarks/tree/main/benchmarks/transactional-authorization-consistency)**

An agent must decide whether a transaction can be committed when permissions, approvals and record versions are only partially observable. The benchmark tests whether policies preserve authorization, atomic updates and confidentiality in every compatible history while minimizing service cost. Its 32 held out ledgers span three communication schedules.

**[Adaptive Privacy Filters](https://github.com/Secure-Hes/AI-Security-Benchmarks/tree/main/benchmarks/adaptive-privacy-filters)**

An interactive service must respond to useful analytical requests without disclosing protected information to an analyst who adapts requests based on previous responses. Across 47 held out synthetic inputs, the benchmark tests whether a response policy maximizes legitimate utility while meeting exact privacy budgets for the complete interaction.

All three benchmarks provide public participant environments, worked practice examples and independent practice verification. The complete evaluator packages are maintained outside the current public participant directories. For controlled evaluations, agents receive only the participant environment; previously published material is treated as development data rather than unseen evidence.

[TLS DNS Identity Matching](https://github.com/Secure-Hes/AI-Security-Benchmarks/tree/main/benchmarks/tls-dns-identity): a public conformance benchmark for determining whether a certificate's DNS name matches the intended service, a foundational identity property in distributed systems.

## Research direction: security and privacy in agent networks

The central research question motivates four related questions:

1. How do communication topology, information sharing and partial observability affect what a network of agents can know, decide and safely accomplish?
2. Under what conditions do delegated authority and interdependent decisions preserve or violate system level security guarantees, even when individual actions appear valid?
3. How do adaptive exchanges and correlated information disclosures influence the privacy guarantees of an interacting system?
4. How can formal models and controlled empirical evaluations establish when guarantees at the level of individual agents extend to the network, and when they fail?

My prospective experimental approach is to derive security properties from explicit models of communication, information and authority, then use controlled computational experiments to evaluate those properties. Comparisons of isolated and interacting agents under controlled computational budgets would measure collective performance, policy compliance, privacy loss and the effect of oversight. The benchmark collection provides synthetic environments for investigating particular aspects of these questions; it does not yet establish guarantees for deployed AI agent networks.

This direction connects my background in network science and security to emerging questions in [multiagent AI safety](https://deepmind.google/blog/investing-in-multi-agent-ai-safety-research/) and [frontier capability assessment](https://deepmind.google/frontier-safety/).
