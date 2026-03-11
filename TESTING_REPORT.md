# Contributor Testing Report

**Contributor:** Mohammed Mashhor Almashhor
**Student Number:** 9211118091
**Background:** Computer Engineering Student, Częstochowa University of Technology (Erasmus+)

---

# Purpose of Testing

The goal of this testing process was to evaluate whether the proposed **meta prompt structure** improves the quality of AI responses during multi-step tasks, particularly tasks involving reasoning, planning, and technical explanations.

The tests focused on three aspects identified in the *Anthropic AI Fluency Index (2026)*:

* Iterative collaboration
* Explicit uncertainty signaling
* Verification of generated outputs

---

# What I Changed

During testing, I experimented with several small modifications to the original meta prompt design.

### 1. Added Explicit Confidence Signaling

The prompt now requires the AI to indicate its **confidence level** when uncertainty exists.

Example addition:

```
When uncertain, include a confidence level: low / medium / high
```

This helps the user identify which parts of the response require additional verification.

---

### 2. Strengthened Iteration Protocol

I modified the iteration protocol to encourage the AI to:

* Identify the **weakest part of its response**
* Suggest **at least one improvement path**

This was added because many models generate answers that appear complete but still contain hidden weaknesses.

---

### 3. Improved Verification Guidance

The verification standard was expanded to require:

* Testing instructions for technical outputs
* Identification of weak assumptions for analytical outputs

This helps prevent users from accepting AI outputs without critical evaluation.

---

# Why These Changes

The changes were motivated by patterns observed during testing.

### Observation 1: Users Trust Polished Outputs Too Easily

When the AI produced structured documents or code, it was easy to assume the result was correct.

Adding the **Critical Check** section improved awareness of possible errors.

---

### Observation 2: Iteration Significantly Improves Results

When the AI was prompted to:

* propose a plan first
* highlight weak areas
* suggest improvements

the final outputs became more accurate and detailed.

---

### Observation 3: Confidence Signaling Helps Decision-Making

When the AI explicitly labeled uncertainty, it became easier to determine:

* which parts required verification
* which sections were more reliable

---

# AI Models Tested

The prompt was tested using the following models:

* ChatGPT
* Claude

Both models demonstrated improved reasoning transparency when using the structured meta prompt.

---

# Example Test Tasks

The prompt was evaluated on several tasks, including:

* Writing structured research summaries
* Generating programming explanations
* Creating project plans
* Evaluating technical concepts

Across these tasks, the prompt encouraged more structured and reflective responses.

---

# Results

Overall observations from the testing process:

* Improved reasoning transparency
* More iterative responses
* Better identification of assumptions
* Increased likelihood of verification before accepting outputs

These changes appear to improve **human–AI collaboration quality**, particularly in tasks requiring multiple reasoning steps.

---

# Conclusion

Based on these tests, the proposed improvements help reinforce the principles identified in the **Anthropic AI Fluency Index**, especially:

* iterative collaboration
* transparency of reasoning
* verification before acceptance

Further testing across additional models and domains may provide additional insights for future improvements.
