# Custom Orchestrator for Multi-Phase Agentic Code Generation

**To:** Anthropic Claude Code Research Team  
**From:** Plantrix (IBM Sterling OMS Customization Agent)  
**Date:** 2026-12-02  
**Topic:** Research problem and custom orchestration design for domain-specific code generation

---

## Problem Statement

**Context:** Building a production-grade code generation agent for IBM Sterling Order Management System (OMS) customizations.

**Core Challenge:** Generating production-ready Java code requires a **multi-phase workflow with phase-specific constraints** that standard agentic loops cannot express:

1. **Different tool availability per phase** (research has all tools; clarification and generation have zero)
2. **Different output expectations per phase** (research: evidence; clarification: questions; generation: code)
3. **Context flow across phases** (research findings must inform clarification questions; research + user answers must ground code generation)
4. **Phase-gating based on completion criteria** (not based on tool calls or token limits)

Standard agentic patterns (Tool Runner, Managed Agents) treat the loop as:
> *"While model wants to call tools → execute tool → add result → continue"*

But Plantrix needs:
> *"Phase 1: Gather evidence. Phase 2 (no tools): Ask questions grounded in Phase 1. Phase 3 (no tools): Generate code citing Phase 1 + Phase 2."*

This is a **workflow orchestration problem**, not a tool execution problem.

---

## Functional Use Case

### End-to-End Flow: Sterling User Exit Code Generation

**User Request:** *"Generate a User Exit that corrects supply data from an external system"*

### Phase 1: Research (Tool-Enabled)
**Goal:** Gather comprehensive evidence for understanding the requirement  
**Available Tools:** `list_available_user_exits`, `get_ue_implementations`, `query_kg`, `get_sterling_columns`, `retrieve_skills_tool`, `sterling_framework_guide`, etc.

**Agent Execution:**
```
Claude: "I'll research available User Exits for supply correction..."
  → Calls: list_available_user_exits()
  → Calls: get_ue_implementations("INVGetSupplyCorrectionUE")
  → Calls: retrieve_skills_tool("Supply APIs")
  → Calls: query_kg("Supply table schema")

Output: Structured findings with citations
"[Source: retrieve_skills_tool] Supply correction requires YFCDOM manipulation..."
"[Source: query_kg] INV_ADJUSTMENT table has columns: ADJUSTMENT_ID, ITEM_ID..."
```

**Research Blocker Detection:**
If `retrieve_skills_tool` returns `research_complete: false`, custom orchestrator injects:
```
"RESEARCH BLOCKER: Call these required actions:
 1. get_ue_schemas(INVGetSupplyCorrectionUE)
 2. get_table_relationships(INV_ADJUSTMENT)"
```
Agent re-runs with forced additional calls.

---

### Phase 2: Clarification (No Tools Available)
**Goal:** Ask 2–3 clarification questions **grounded in research findings**  
**Available Tools:** None (enforced by orchestrator)

**Agent Execution:**
```
Claude receives:
  - Research findings from Phase 1 (injected in system context)
  - Explicit instruction: "Do NOT call tools. Ask questions grounded in research."

Output:
"**Q1: The research found two approaches—DOM-based vs. event-based. 
       Which should we use?**

 **Q2: Supply correction can be synchronous or asynchronous.
       What's your requirement?**

 **Q3: The schema shows ADJUSTMENT_STATUS field.
       Should we validate status before processing?**"
```

**Key Constraint:** Clarification questions must reference specific research findings. If Claude tries to call tools or ask generic questions, it violates phase contract.

---

### Phase 3: Generation (No Tools, Evidence-Based)
**Goal:** Generate complete, production-ready, compilable Java code  
**Available Tools:** None (enforced by orchestrator)  
**Inputs:** Research findings + user answers from Phase 2

**Agent Execution:**
```
Claude receives:
  - Full research context (APIs, schemas, patterns from Phase 1)
  - User answers: "Event-based, asynchronous, validate status"
  - Explicit instruction: "Ground code in research. Cite APIs and patterns used."

Output:
```java
package com.yantra.yfs.ext;

import com.yantra.yfs.japi.YFSEnvironment;
import com.yantra.yfs.japi.YFSUserExitException;
// (all imports from research_context)

public class INVGetSupplyCorrectionUEImpl implements IINVGetSupplyCorrectionUE {
  public Document process(YFSEnvironment env, Document inXML) 
      throws YFSUserExitException {
    // Implementation using APIs verified in research phase
    // Event-based async approach as per user answer
    // Status validation per user requirement
  }
}
```
**Code must be:**
- Complete (not pseudocode or templates)
- Compilable (all imports, correct signatures)
- Grounded in evidence (every API used was found in research)
```

---

## Custom Orchestrator Design Choices

### 1. Phase-Gated Tool Availability (Lines 280–289)

**Problem:** Standard loops give the agent access to all tools at all times. This breaks phase discipline.

**Solution:**
```javascript
let phaseTools = anthropicTools;
if (phase === "clarification" || phase === "generation") {
  phaseTools = []; // Explicit: zero tools for these phases
}
```

**Why:** Prevents Claude from researching during clarification (must ask questions) or skipping research during generation (must cite evidence).

---

### 2. Phase-Specific System Prompts with Explicit Contracts (Lines 103–209)

**Problem:** Generic system prompts don't enforce phase-specific behavior.

**Solution:**
```javascript
const PHASE_PROMPTS: Record<CodeGenPhase, string> = {
  research: `Use tools strategically. CITE SOURCE for every finding...`,
  clarification: `STOP. Do NOT research. Do NOT call tools. Ask 3 questions grounded in findings.`,
  generation: `Generate code grounded in research + answers. Do NOT call tools.`
}
```

**Why:** Makes phase intent explicit and measurable. Claude can't claim "I didn't understand the phase requirement."

---

### 3. Research Context Injection (Lines 298–320)

**Problem:** Clarification and generation phases need to reference Phase 1 findings, but that data isn't in the conversation by default.

**Solution:**
```javascript
if (phase === "clarification" && req_body.research_context) {
  systemBlocks.push({
    type: "text",
    text: `## RESEARCH CONTEXT\n${JSON.stringify(research_context)}`
  });
}
```

**Why:** Allows later phases to ground decisions in actual evidence without re-researching.

---

### 4. Research Blocker Detection (Lines 531–550)

**Problem:** Sometimes one tool call reveals that research is incomplete. Standard loops would just move forward.

**Solution:**
```javascript
if (rawResult.research_complete === false && rawResult.required_next_actions?.length > 0) {
  researchBlocker = { actions, reason };
  // On next iteration, inject forced action message
}
```

**Why:** Prevents premature phase transition. If research is incomplete (detected by tool), force additional calls.

---

### 5. Tool Result Caching Within Phase (Lines 490–508)

**Problem:** Tool results are expensive. Duplicate calls waste time and tokens.

**Solution:**
```javascript
const cacheKey = toolCache.getCacheKey(toolUse.name, toolUse.input);
if (toolCache.has(cacheKey)) {
  return cachedOutput; // Skip MCP call
}
```

**Why:** Keeps research phase efficient. If Claude calls the same tool twice, return cached result.

---

### 6. Evidence Chain Tracking (Lines 648–688)

**Problem:** Hard to debug which research informed which decisions.

**Solution:**
```javascript
const phaseOutputs = {
  tools_called: Object.keys(toolMetrics),
  evidence_sources: toolMetrics.map(tool => ({ tool, duration_ms }))
};
// Logged to LangSmith for tracing
```

**Why:** Full transparency on research sources. If generated code is wrong, can trace back to which tools were called and when.

---

## Why Anthropic SDK Doesn't Solve This

### SDK Capability Matrix

| Need | Anthropic SDK | Coverage |
|------|---------------|----------|
| **Tool execution loop** | `Tool Runner` | ✅ 80% (reduces boilerplate) |
| **Phase-gated tool availability** | None | ❌ 0% |
| **Phase-specific system prompts** | Messages API | ✅ 50% (manual management) |
| **Research blocker detection** | None | ❌ 0% (no semantic understanding of tool results) |
| **Context passing across phases** | None | ❌ 0% (no phase abstraction) |
| **Phase transitions** | None | ❌ 0% |
| **Tool result caching** | None | ❌ 0% |

### Specific Gaps

#### Gap 1: Tool Runner Automates Execution, Not Orchestration

**Tool Runner does:**
```
while (tool_calls) {
  execute_tools();
  add_results_to_messages();
}
```

**But doesn't do:**
- Decide which tools are available per phase
- Inject research context into later phases
- Detect semantic blockers in tool results
- Enforce phase-specific output formats

**Code Reality:**
```javascript
// Tool Runner: Generic loop
while (model.wants_tools) {
  results = execute_tools();
  messages.add(results);
}

// Plantrix: Phase-aware loop
while (callCount < MAX_CALLS_PER_PHASE) {
  if (phase === "clarification") tools = [];  // ← Can't do this with Tool Runner
  results = execute_tools();
  if (research_blocker_detected) inject_new_message();  // ← Tool Runner doesn't support
  messages.add(results);
}
```

#### Gap 2: Managed Agents API Loses Tool-Gating Control

**Managed Agents:**
- ✅ Fully managed execution
- ❌ Agent sees all tools all the time
- ❌ No way to inject phase-specific context
- ❌ No way to detect semantic blockers in results

**To use Managed Agents, we'd have to:**
- Accept that agents can call tools in clarification phase (violates contract)
- Or hide tools at the MCP level (but then research phase can't see them either)

#### Gap 3: Prompt Caching Doesn't Replace Phase Context Injection

SDK's prompt caching (now available) helps with performance but doesn't address the structural problem: **how do you tell Claude "research phase has tools; clarification has none" without custom orchestration?**

**Example:** Even with caching, this doesn't work:
```javascript
// Can't express: "In this request, disable these tools based on a variable"
messages.stream({
  system: [`General rules`, `Phase: ${phase}`],  // ← Phase info alone doesn't gate tools
  tools: anthropicTools,  // ← All tools always available
})
```

The SDK has no abstraction for "conditional tool availability."

---

## Why Custom Orchestration is Justified

**This is not a case of "over-engineering."** The orchestration solves a real problem that the SDK explicitly doesn't address:

1. **Multi-phase workflows with different rules per phase** ← Domain-specific, not generic
2. **Semantic blocker detection in tool results** ← Requires application logic
3. **Context flow across phases** ← Requires explicit orchestration
4. **Tool availability gating per phase** ← Not expressible in Messages API

**Refactoring opportunities exist** (extract phase logic into classes), but switching SDKs wouldn't simplify the architecture. The complexity is inherent to the problem, not the implementation.

---

## Suggested SDK Enhancements

If Anthropic were to address this pattern, consider:

### 1. Phase/Mode Support
```typescript
// Hypothetical future API
messages.stream({
  model: "claude-opus-5-5",
  system: BASE_SYSTEM,
  mode: {
    type: "phases",
    phases: [
      { name: "research", tools: allTools },
      { name: "clarification", tools: [], system_addendum: CLARIFICATION_PROMPT },
      { name: "generation", tools: [], system_addendum: GENERATION_PROMPT }
    ]
  }
})
```

### 2. Result Interceptor Hooks
```typescript
// Intercept tool results before adding to messages
messages.stream({
  tools: [...],
  onToolResult: async (toolName, result) => {
    if (toolName === "retrieve_skills_tool" && !result.research_complete) {
      return { action: "REQUERY", requiredTools: result.required_next_actions };
    }
  }
})
```

### 3. Context Layers
```typescript
// Pass context between phases without manual injection
messages.stream({
  system: BASE_SYSTEM,
  contextLayers: {
    research: false,
    clarification: { researchPhaseData: true },
    generation: { researchPhaseData: true, clarificationAnswers: true }
  }
})
```

---

## Conclusion

**Plantrix's custom orchestrator isn't a workaround—it's the domain-specific application of generic SDK primitives.** The complexity is in the requirements (3-phase workflow with phase-specific rules), not the tool choice.

The Anthropic SDK provides excellent foundations (Messages API, Tool Runner, streaming). But **workflow orchestration above that layer is application code**, not SDK code. This is similar to how Django provides HTTP handling but you still write view logic.

**Research Value:** This pattern—phase-gated tools, context injection, semantic blocker detection—may be valuable for other multi-stage code generation systems (SQL generation, infrastructure-as-code, documentation generation).

A future SDK enhancement addressing "staged agentic workflows" could reduce boilerplate significantly.

---

## References

- **Route Handler:** `frontend/src/app/api/code-generation/route.ts` (lines 215–722)
- **Phase Prompts:** Lines 103–209
- **Orchestration Loop:** Lines 365–632
- **Research Blocker:** Lines 531–550
- **Context Injection:** Lines 298–320
