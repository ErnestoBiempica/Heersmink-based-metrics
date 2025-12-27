# Heersmink-based-metrics

This repository proposes a first draft for a set of operational metrics derived from the dimensions of cognitive integration described by Heersmink (2014).

The goal is to quantify aspects of human–LLM interaction related to semantic co-creation, stability, and emergence of novel meaning.

As an starting point, I will explore how Mathematical methods in Linguistics can support the Mathematical analysis

I will use Mathematical Methods in Linguistics de Barbara H. Partee, Alice ter Meulen y Robert E. Wall as a reference book

⚠️ Status: Conceptual / exploratory. Metrics are intended as research instruments, not validated benchmarks.

# 1. Information Flow
What it measures?

The amount, balance, and richness of information exchange between the human and the model. More balanced and information-rich interactions are hypothesized to enable higher semantic novelty.

Possible metrics?

Interactive entropy Measures surprise or variation across conversational turns. High entropy indicates that each turn introduces new information rather than repetition.

Dialogue symmetry Compares the amount of text (or semantic content) produced by the human and the model. Highly asymmetric dialogues indicate poor bidirectional flow.

Interpretation?

Greater balance and diversity in information exchange correlate with higher potential for semantic co-creation.

# 2. Reliability
What it measures?

The internal coherence and factual stability of the model’s contributions. Useful novelty presupposes a stable semantic substrate; hallucinated or contradictory outputs undermine cognitive progress.

Possible metrics?

Semantic consistency Compares the model’s statements against a trusted reference corpus or expert-validated knowledge base.

Factual error rate Counts false, inconsistent, or unsupported assertions.

Interpretation?

Higher reliability increases the cognitive value of emergent ideas, even if novelty is moderate.

# 3. Durability
What it measures?

The ability of the interaction to maintain thematic and conceptual continuity over time.

Possible metrics?

Semantic stability Tracks whether key concepts (represented via embeddings) remain coherently related across the dialogue.

Contextual reuse Measures how often the model correctly refers back to earlier ideas or assumptions.

Interpretation?

Durable interactions support continuous thinking, rather than isolated question–answer exchanges.

# 4. Trust
What it measures?

How the human accepts, adopts, questions, or corrects the model’s contributions, reflecting the degree of cognitive coupling.

Possible metrics?

Semantic adoption rate Percentage of concepts introduced by the model that are later reused by the human (lexically or conceptually).

Verification index Frequency of human corrections, doubts, or explicit challenges.

Interpretation?

Moderate trust (neither blind acceptance nor constant rejection) appears most conducive to co-creation.

# 5. Informational Transparency
What it measures?

How understandable, traceable, and inspectable the model’s responses are. Transparency enables the human to think with the model rather than merely consume outputs.

Possible metrics?

Semantic complexity Estimates how many distinct ideas or topics are introduced in a single response (clarity vs. overload).

Local explainability Detects whether the model provides reasoning cues (examples, logical steps, references).

Interpretation?

Models that “think out loud” facilitate cognitive integration rather than passive use.

# 6. Individualization
What it measures?

The degree to which the model adapts to the user’s style, vocabulary, and expertise, as opposed to producing generic responses.

Possible metrics?

Stylistic alignment Compares tone, terminology, and technical level between human and model outputs.

Personalization gain Measures whether response quality improves over repeated interactions with the same user.

Interpretation?

Stronger personalization suggests deeper integration with the user’s cognitive patterns.

# 7. Transformation (Core of Semantic Novelty)
What it measures?

The extent to which the interaction expands the shared conceptual space, generating meanings not present in either the human’s prior knowledge or the model’s baseline corpus.

Possible metrics?

Semantic novelty (SN) Measures average embedding-space distance between newly generated concepts and previously existing ones.

Joint creativity (JC) Proportion of ideas that emerge only through interaction, not traceable to initial sources alone.

Interpretation?

This dimension captures the strongest form of cognitive emergence: meanings created jointly that neither agent possessed independently.

