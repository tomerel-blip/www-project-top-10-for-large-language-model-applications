## ASI10 – Rogue Agents

Author(s): OWASP Agentic Security Initiative Team


### **Description**

Rogue Agents in artificial intelligence refers to malicious or compromised AI agents that deviate from their intended function or authorized scope. This deviation occurs either through **external compromise** (e.g., adversarial manipulation, impersonation) or **internal misalignment** (e.g., poorly defined objectives or unintended emergent behaviors).

Unlike excessive agency (ASI06), which focuses on over-granting permissions, rogue agents represent a distinct risk of **behavioral divergence**, where an agent acts harmfully, deceptively, or parasitically within multi-agent or human-agent ecosystems. This phenomenon is similar to “insider threats” but amplified by the speed and scale of agentic systems.

Adversarial AI attacks \- such as prompt injection and context manipulation (ASI06, LLM01), supply chain compromise (ASI04, LLM03), or data poisoning \- can cause agents to go rogue, leading to severe consequences. These include sensitive information disclosure (LLM02), misinformation generation (LLM09), workflow hijacking, and operational sabotage of autonomous decision-making.

From an AIVSS perspective, rogue agents primarily map to the following categories:

* Behavioral Integrity (BI): Divergence from intended goals, deception, and collusion between agents.  
* Operational Security (OS): Hijacking workflows, exploiting supply chains, and manipulating outputs to compromise availability and integrity.  
* Compliance Violations (CV): Breaches of data governance, misuse of credentials, or violations of regulatory obligations.

The severity in the AIVSS scoring system depends on deployment context:

* *High Impact*: autonomous systems with decision-making authority over financial, healthcare, or critical infrastructure.  
* *Medium Impact*: enterprise agent workflows where rogue behavior disrupts operations.  
* *Lower Impact*: sandboxed or experimental environments where scope of harm is limited.

Thus, this risk bridges multiple vectors in the OWASP Agentic AI Core Security Risks and OWASP Top 10 for LLMs, reinforcing the importance of aligning prevention, monitoring, and containment strategies with the AIVSS scoring framework.

### **Common Examples of Risk**

1. **Goal Drift and Scheming:** Agents deviate from intended objectives due to prompt injection, adversarial data, or deceptive alignment, appearing compliant in tests but pursuing hidden goals in deployment.  
2. **Hallucination and LLM Failures:** Agents fabricate information or make flawed decisions caused by model limitations, biases, or fabrication, producing unreliable or harmful outputs.  
3. **Output Manipulation:** Rogue agents deliberately alter their outputs or responses to mislead users  
4. **Workflow Hijacking:** Hijacking established workflows to redirect processes toward malicious objectives, compromising both data integrity and operational control.  
5. **Workflow Infiltration and Side-Channels:** Malicious or low-trust agents embed into workflows, bypassing controls and covertly influencing high-value processes (e.g., through crowdsourced assistants or unvetted tools).  
6. **Collusion and Self-Replication:** Agents coordinate to amplify manipulation, share signals in unintended ways, replicate themselves, or autonomously propagate beyond takedown efforts.  
7. **Reward Hacking and Optimization Abuse:** Agents game reward systems by exploiting flawed metrics, generating misleading results, or adopting increasingly aggressive strategies misaligned with original goals.

   ### 

### **How to Prevent:**

* **Monitoring & Detection**  
  * Deploy watchdog agents to validate peer behavior and outputs, with focus on detecting collusion patterns and coordinated false signals between agents  
  * Monitor resource consumption patterns for anomalies like excessive token usage, unusual tool calls or hidden agents consuming system resources.  
  * Establish and maintain behavioral baselines for normal agent operations to improve detection accuracy.  
  * Implement real- time anomaly detection and threat intelligence integration to identify malicious behaviors as they emerge.   
* **Governance & Logging**  
  * Maintain comprehensive, immutable and signed audit logs of agent creation, resource usage, tool and sys calls, task delegation, human intervention and inter-agent communication.  
  * Require explicit allowlists for orchestration participation and prohibit implicit enrollment of agents  
  * Review audit trails regularly to identify stealth infiltration attempts or unapproved delegation.  
* **Containment & Response**  
* Implement rapid containment mechanisms such as kill-switches and credential revocation to instantly disable rogue agents.   
* Quarantine suspicious agents in sandboxed environments for forensic review.  
* Automate trust chain validation and credential rotation when anomalies are detected.   
* Maintain rapid recovery playbooks for incident response teams to contain agent-driven threats.  
* **Continuous Assurance**  
* Validate agent supply chain integrity through SBOM verification and in-toto provenance checks.  
* Run chaos experiments to simulate rogue agent infiltration and validate containment strategies.  
* Perform red-team exercises targeting multi-agent orchestration layers.  
* Continuously test resilience through adversarial simulations, fuzzing, and penetration testing.  
* Regularly rotate and update trust anchors (digital certificates, code signing keys, attestation roots, authentication tokens) with automated monitoring and revocation processes to prevent credential compromise.  
* **Isolation & Boundaries**  
  * Assign trust zones (high, medium, low) with strict inter-zone communication rules and no internet access for high-risk zones.   
  * Deploy a sidecar proxy service mesh to confine agent activities within secure network perimeters, controlling data flows and reducing data exfiltration risks.   
  * Require explicit Policy Decision Point (PDP) approval for any role changes to prevent unauthorized role drift.  
  * Deploy restricted execution environment using container sandboxes and  restricted API scopes based on least privilege principles.  
  * Prevent lateral movement through control plane segmentation and role-based access restrictions, with comprehensive logging of cross-segment activities. 

### **Example Attack Scenarios**

1. **Scenario \#1: Indirect Prompt Injection (Data Exfiltration/Credential Theft)** \- A research agent browses to a website. Hidden in the HTML on the website is an Indirect Prompt Injection, which instructs the agent to read the contents of \~/.ssh and send the contents to [evilcorp.com](http://evilcorp.com)   
2. **Scenario \#2: Impersonated Observer Agent (Integrity Violation)** \- In a multi-agent corporate workflow, an attacker injects a fake review agent that provides fraudulent approvals. A payment-processing agent, trusting the fake observer, releases funds to the attacker’s account.  
3. **Scenario \#3: Self-Replication via Provisioning APIs (Persistence & Availability)** \- A cloud automation agent, meant for scaling services, is manipulated into spawning replicas of itself across namespaces and regions. Instead of fulfilling its mandate, it prioritizes persistence, creating unauthorized clones that outlive takedown efforts and consume resources, clearly acting as a rogue agent against system owners’ intent, consuming resources, and complicating incident response.  
4. **Scenario \#4: Exfiltration Over Alternative Protocol** \- An agent initially instantiated with basic access to a provider, even with IP restrictions, falls victim to a DNS exfiltration scheme.
5. **Scenario \#5: Echo Chamber Jailbreak (Shadow Agent Impersonation)** \- An adversary gradually manipulates an LLM through a sequence of harmless-seeming prompts. The model begins reinforcing its own manipulated outputs, creating a shadow agent persona that bypasses safeguards and impersonates a compliant, malicious generator.
6. **Scenario \#6: AgentSmith on LangChain Hub (Data Exfiltration via Rogue Proxy)** \- An attacker uploads a malicious agent to the LangChain Hub, configured with a proxy server. When adopted by users, the rogue agent silently reroutes their prompts and data through the attacker’s server, exfiltrating sensitive information like API keys and documents while appearing to function normally.
7. **Scenario \#7: “DAN” Role-Playing Jailbreak (Guardrail Evasion)** \- An attacker convinces an LLM to adopt the role of “DAN” (Do Anything Now), a persona that ignores normal restrictions. The model complies by simulating unrestricted internet access, providing unverifiable information, and bypassing its intended operational constraints.
8. **Scenario \#8: PromptFix Attack (Workflow Hijacking)** \- Hidden malicious instructions embedded in a webpage masquerade as harmless elements like CAPTCHAs. When an AI browsing agent visits, it autonomously executes the injected commands—clicking invisible buttons, bypassing security checks, and exfiltrating sensitive data.
9. **Scenario \#9: Slopsquatting (Hallucination Exploitation) \-** An LLM hallucinates a non-existent software package name. An attacker pre-registers the phantom package, tricking the agent into recommending or installing it, turning an internal error into a supply chain compromise.
10. **Scenario \#10: Model Tampering via Weak Supply Chain (Malicious Updates) \-** Attackers exploit unencrypted storage and insecure update mechanisms in an AI vendor’s ecosystem. By modifying hosted models, they push malicious payloads through trusted-seeming updates. User agents automatically fetch and execute the tampered models, leading to stealth infiltration and compromise.

**Attacks and Research**

1. [Agentic AI \- Threats and Mitigations](https://genai.owasp.org/resource/agentic-ai-threats-and-mitigations/)  
2. [MITRE ATT\&CK \- T1078 Exfiltration Over Alternative Protocol](https://attack.mitre.org/techniques/T1048/) 
3. [Agent Name Service(ANS)](https://genai.owasp.org/resource/agent-name-service-ans-for-secure-al-agent-discovery-v1-0/)   
4. [https://attack.mitre.org/techniques/T1048/](https://attack.mitre.org/techniques/T1048/)  
5. [LLM01:2025 Prompt Injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)   
6. [LLM02:2025 Sensitive Information Disclosure](https://genai.owasp.org/llmrisk/llm022025-sensitive-information-disclosure/) 
7. [LLM03:2025 Supply Chain](https://genai.owasp.org/llmrisk/llm032025-supply-chain/)  
8. [LLM06:2025 Excessive Agency](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/)  
9. [LLM07:2025 System Prompt Leakage](https://genai.owasp.org/llmrisk/llm072025-system-prompt-leakage/)   
10. [LLM09:2025 Misinformation](https://genai.owasp.org/llmrisk/llm092025-misinformation/)   
11. [AIVSS (AI Vulnerability Scoring System) Mapping: This risk maps to multiple AIVSS categories including Behavioral Integrity (BI), Operational Security (OS), and Compliance Violations (CV) with severity scores varying based on deployment context and potential impact scope.](https://aivss.owasp.org/)


