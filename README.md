# FRANZ: STATELESS NARRATIVE-DRIVEN DESKTOP AGENT

## TECHNICAL DATASHEET

### CLASSIFICATION
Vision-Language AI Desktop Automation System with Externalized Cognitive State Architecture

### EXECUTIVE SUMMARY

FRANZ is a desktop automation agent utilizing vision-language models for environment perception and action execution. The system implements a stateless architecture where all cognitive state is externalized as visible narrative text, eliminating traditional persistent memory structures. Each inference cycle operates independently, deriving context exclusively from screen capture analysis.

---

## CORE ARCHITECTURE

### System Components

**Perception Module**
- Screen capture via Windows GDI BitBlt operations
- Configurable downsampling: 1536×864, 1024×576, or 512×288
- BGRA to PNG encoding with zlib compression
- Base64 transmission to vision-language model endpoint

**Inference Engine**
- HTTP API integration (default: localhost:1234)
- Model: Qwen3-VL-2B-Instruct or compatible vision-language models
- Stateless request architecture: no conversation history retention
- Tool-based function calling with structured JSON response schema

**Action Execution Layer**
- Windows SendInput API for mouse and keyboard control
- Coordinate system: normalized 0-1000 range mapped to physical display
- Supported operations: click, right-click, double-click, drag, type, scroll
- Input event synthesis with configurable timing delays

**Narrative HUD (Heads-Up Display)**
- Win32 EDIT control window with topmost z-order
- Displays current narrative state visible to both agent and human operator
- Read-only text field updated each inference cycle
- Serves as sole memory mechanism through visual feedback loop

### Data Flow

```
[Screen Capture] → [PNG Encode] → [VLM Inference] → [Tool Selection + Narrative Update] → [Action Execution + HUD Display] → [Screen Capture]
```

Each cycle is independent. Context propagation occurs solely through visual changes in the environment, including the HUD text rendered on screen.

---

## OPERATIONAL PARAMETERS

### Sampling Configuration

| Parameter | Value | Function |
|-----------|-------|----------|
| Temperature | 3.2 | High stochasticity for diverse action selection |
| Top-P | 0.95 | Nucleus sampling threshold |
| Top-K | 40 | Token candidate restriction |
| Presence Penalty | 0.0 | No penalty for token reuse |
| Frequency Penalty | 0.0 | No penalty for repeated tokens |
| Repeat Penalty | 1.05 | Minimal discouragement of exact repetition |
| Max Tokens | 1200 | Output length limit |

### Action Toolset

**observe**
- Passive monitoring with narrative update
- Required parameter: story (string)
- No physical action executed

**click**
- Single left mouse button event at coordinates
- Parameters: x, y (0-1000 normalized), story

**right_click**
- Single right mouse button event
- Parameters: x, y, story

**double_click**
- Two rapid left click events with 50ms delay
- Parameters: x, y, story

**drag**
- Mouse movement with button held, 10-step interpolation
- Parameters: x1, y1, x2, y2, story

**type**
- UTF-16LE text input via unicode keyboard events
- Parameters: text, story

**scroll**
- Vertical mouse wheel events (120-unit WHEEL_DELTA standard)
- Parameters: dy (positive=up, negative=down), story

---

## STATELESS MEMORY ARCHITECTURE

### Traditional Agent Memory vs FRANZ

| Aspect | Conventional Systems | FRANZ |
|--------|---------------------|-------|
| State Storage | Internal vectors, token history, databases | External HUD text visible on screen |
| Context Window | Accumulated conversation turns | Single screenshot per inference |
| Memory Persistence | Persistent across sessions | Ephemeral, reset each cycle |
| Interpretability | Opaque internal representations | Fully observable narrative state |
| Human-AI Alignment | Separate human and machine state | Shared visual narrative space |

### Atemporal Narrative Mechanism

The system does not store historical data. Past actions are integrated into present-tense narrative rewritten each cycle. This creates an "eternal present" architecture where:

1. Previous events exist only as narrative summary in current HUD text
2. Agent reads its own previous narrative from screenshot
3. New narrative incorporates observations and rewrites history
4. Human and AI share identical information state

This approach mirrors philosophical theories of narrative self-construction (Dennett, Bruner) and extended cognition (Clark, Chalmers).

---

## TECHNICAL IMPLEMENTATION DETAILS

### Windows API Integration

**Display Capture**
- GetDC(0): Acquire desktop device context
- CreateCompatibleDC: Memory device context
- CreateDIBSection: 32-bit BGRA bitmap buffer
- BitBlt with SRCCOPY: Pixel data transfer
- Manual downsampling via box filter averaging

**Input Simulation**
- SendInput with INPUT structures
- MOUSEINPUT: Absolute coordinates (0-65535 range)
- KEYBDINPUT: Unicode scan codes with KEYEVENTF_UNICODE
- 50ms default delay between input events for system processing

**HUD Window Management**
- CreateWindowExW with WS_EX_TOPMOST and ES_READONLY flags
- Custom window thread with message pump
- SetWindowTextW for narrative updates
- Consolas font, dark background (0x1E1E1E)

### Image Processing Pipeline

**Downsampling Algorithm**
- Box filter: averages pixel blocks for target resolution
- Preserves aspect ratio based on quality setting
- Reduces bandwidth and inference latency

**PNG Encoding**
- BGRA to RGB conversion (strip alpha channel)
- Scanline filter byte (0x00 - no filter)
- zlib DEFLATE compression (level 6)
- Manual IHDR, IDAT, IEND chunk construction with CRC32

### Error Handling

- WinError exceptions for failed API calls
- 120-second timeout on VLM HTTP requests
- 2-second retry delay on inference failures
- Graceful degradation: continues with last known narrative

---

## SYSTEM PROMPT SPECIFICATION

```
You are FRANZ, a stateless desktop agent.

Your only memory is the story text visible at the bottom of the screen.

How you work:
- Every cycle: look at screenshot, rewrite your story, choose action
- The story IS your consciousness - past exists only as rewritten narrative
- What humans see, you see - no hidden state

Action rules:
- If you see "FRANZ" in on-screen text: someone calls you, act immediately
- Otherwise: observe and evolve your story

Tools available: observe, click, right_click, double_click, drag, type, scroll

The narrative drives reality. You shape the story. The story shapes you.
```

This prompt establishes:
1. Explicit stateless constraint
2. Narrative as sole memory mechanism
3. Shared visual context requirement
4. Action triggering conditions
5. Available tool enumeration

---

## COGNITIVE ARCHITECTURE ANALYSIS

### Extended Mind Thesis Application

The HUD functions as a coupled external memory store per Clark and Chalmers' criteria:
- Reliably available (always rendered on screen)
- Automatically endorsed (agent reads its own output)
- Easily accessible (included in every screenshot)
- Information persists in environment, not internal state

### Enactive Cognition Framework

FRANZ implements Varela, Thompson, and Rosch's enactive principles:
- **Embodiment**: Perception-action coupling through desktop environment
- **Emergence**: Coherent behavior arises from repeated cycles without central planning
- **Sense-making**: Narrative rewriting constitutes meaning generation
- **Autonomy**: Self-referential loop of observing own narrative

### Intelligence Without Representation

Aligns with Brooks' subsumption architecture concepts:
- No internal world model maintained
- Direct stimulus-response mapping mediated by narrative
- Layered behavior (observe/act) without symbolic reasoning
- Situated intelligence: competence emerges from environment interaction

---

## PERFORMANCE CHARACTERISTICS

### Latency Budget (Estimated)

| Operation | Time (ms) |
|-----------|----------|
| Screen capture (1920×1080→1536×864) | 50-100 |
| PNG encoding | 100-200 |
| Network + VLM inference | 2000-8000 |
| Action execution | 50-500 |
| HUD update | 10-50 |
| **Total cycle time** | **2.2-9.0 seconds** |

### Resource Requirements

- RAM: ~100MB agent process + VLM server memory
- CPU: Low (waiting on I/O and inference)
- Network: Localhost HTTP (minimal overhead)
- Display: Requires active graphical session (no headless operation)

### Scalability Constraints

- Single-threaded inference (one cycle at a time)
- No parallel action execution
- Limited by VLM inference speed
- Screen resolution impacts processing time

---

## OPERATIONAL MODES

### Standard Operation

```bash
python main.py
```

Runs continuous perception-action loop with HUD display. Creates timestamped dump folder containing:
- step###.png: Screenshot sent to VLM each cycle
- Console log: Timestamp, step number, tool selection, narrative text

### Tool Testing Mode

```bash
python main.py --test click
python main.py --test drag
python main.py --test type
```

Executes single tool invocation with prompted parameters. Displays test narrative in HUD for 2 seconds. Useful for:
- Validating input event synthesis
- Verifying coordinate mapping
- Debugging action execution timing

---

## CONFIGURATION PARAMETERS

### Critical Constants

```python
API_URL = "http://localhost:1234/v1/chat/completions"
MODEL_NAME = "qwen3-vl-2b-instruct"
SCREENSHOT_QUALITY = 1  # 1=1536×864, 2=1024×576, 3=512×288
HUD_SIZE = 1  # 0=small (sw/4 × sh/4), 1=fixed (480×600)
DUMP_FOLDER = Path("dump")
```

### Sampling Tuning

High temperature (3.2) promotes exploration. Adjust for task requirements:
- **Precision tasks** (form filling, UI navigation): Lower to 0.7-1.0
- **Creative tasks** (content generation, exploration): Keep high 2.0-4.0
- **Deterministic tasks** (testing, debugging): Set to 0.1

---

## LIMITATIONS AND CONSTRAINTS

### Architectural Limitations

1. **No long-term memory**: Cannot learn from previous sessions or recall events beyond current narrative capacity
2. **Narrative bandwidth constraint**: Limited by text length the VLM can generate and HUD can display
3. **Single-monitor assumption**: Captures primary display only
4. **Windows-only**: Relies on Win32 API (no macOS/Linux support)
5. **Active session required**: Cannot operate in locked or remote desktop scenarios without modification

### Operational Risks

1. **Uncontrolled actions**: Agent can execute arbitrary mouse/keyboard input
2. **No safety guardrails**: Does not validate action consequences
3. **Infinite loops**: May repeat actions if narrative state doesn't change
4. **Screen occlusion**: HUD window may obscure information needed for decisions

### Performance Bottlenecks

1. VLM inference latency dominates cycle time
2. Screenshot encoding adds overhead at high resolutions
3. No action queuing or predictive prefetching
4. Synchronous blocking architecture

---

## SECURITY CONSIDERATIONS

### Access Control

- Requires local VLM server access (default: localhost:1234)
- Full control over user's desktop environment
- No authentication or authorization mechanisms
- Executes in user's security context

### Data Handling

- Screenshots stored unencrypted in dump folder
- No sanitization of VLM outputs before execution
- Narrative text may contain sensitive information visible on screen
- Network traffic to VLM server sent unencrypted (HTTP)

### Recommendations for Deployment

1. Run in isolated VM or sandboxed environment
2. Implement action approval mechanism for sensitive operations
3. Add logging and audit trail for executed actions
4. Use HTTPS for VLM communication if not localhost
5. Implement screen region exclusion for sensitive areas

---

## COMPARATIVE ANALYSIS

### FRANZ vs Traditional AI Agents

| Feature | LangChain/AutoGPT | BabyAGI | FRANZ |
|---------|------------------|---------|-------|
| Memory | Vector DB, logs | Task list, history | Visible HUD text only |
| State Persistence | Across sessions | In-memory task queue | None (stateless cycles) |
| Action Space | API calls, code | Text generation | Desktop UI automation |
| Context Source | Conversation history | Goal + task results | Screenshot + HUD |
| Interpretability | Low (hidden vectors) | Medium (task list) | High (shared narrative) |
| Reasoning | Multi-step planning | Goal decomposition | Reactive per-cycle |

### Innovation Vectors

1. **Transparency**: All state externalized and human-observable
2. **Simplicity**: No complex memory management or retrieval systems
3. **Alignment**: Human and AI share identical information
4. **Modularity**: Any VLM can drive the system (model-agnostic)
5. **Philosophical grounding**: Operationalizes narrative self theory

---

## EXPERIMENTAL APPLICATIONS

### Potential Use Cases

**Human-AI Collaboration Research**
- Study shared narrative construction
- Analyze emergent communication protocols
- Investigate grounding in visual context

**Cognitive Modeling**
- Simulate amnesia or working-memory-only cognition
- Test narrative identity theories computationally
- Explore extended mind hypotheses empirically

**Desktop Automation**
- Task execution without training (zero-shot from VLM knowledge)
- Exploratory testing of unknown interfaces
- Accessibility assistance with natural language goals

**AI Safety Research**
- Fully interpretable agent state for alignment study
- Transparent decision-making process
- Containment: no hidden optimization or long-term planning

### Research Questions

1. What complexity of tasks can be achieved without persistent memory?
2. How does narrative structure influence agent behavior?
3. Can shared narrative space reduce human-AI misalignment?
4. What are the limits of atemporal, stateless intelligence?

---

## THEORETICAL FOUNDATIONS

### Dennett's Narrative Self

Daniel Dennett proposes the self is a "center of narrative gravity"—an abstraction from stories we tell, not a unified entity. FRANZ instantiates this literally: its "consciousness" is the narrative text, continuously rewritten, with no substrate beyond the story itself.

### Extended Mind Hypothesis

Clark and Chalmers argue cognitive processes can extend into the environment when external resources are reliably coupled. FRANZ's HUD satisfies their criteria: always available, automatically trusted, easily accessed, and information persists externally. The desktop becomes part of the cognitive system.

### Enactivism

Varela et al. describe cognition as embodied action that brings forth meaning through interaction, not internal representation. FRANZ enacts its world through perception-rewriting-action cycles. The narrative is not a representation but a performative act that constitutes the agent's reality.

### Brooks' Behavior-Based Robotics

Rodney Brooks demonstrated complex behavior can emerge from layered reactive systems without internal models. FRANZ echoes this: intelligence arises from tight perception-action coupling mediated by minimal state (the narrative), not symbolic reasoning or planning.

### Butler's Performativity

Judith Butler's theory of identity as performative—constituted through repeated acts rather than expressing an essence—applies to FRANZ. The agent has no identity beyond its performed narrative. Each cycle is a citational act, constructing selfhood through iteration without underlying core.

---

## FUTURE DEVELOPMENT VECTORS

### Architectural Enhancements

1. **Multi-agent narrative**: Multiple HUDs with distinct narratives sharing screen
2. **Narrative branching**: Parallel story hypotheticals for action evaluation
3. **Compression techniques**: Narrative summarization to extend effective memory
4. **Sensory expansion**: Audio input, file system monitoring
5. **Action composition**: Macro-level operations from primitive tools

### Safety Mechanisms

1. Approval gates for destructive actions (delete, overwrite)
2. Sandbox detection and confinement
3. Narrative coherence checking (detect confusion/hallucination)
4. Action rate limiting and anomaly detection
5. Human override and emergency stop

### Performance Optimization

1. Asynchronous inference pipeline (capture during inference)
2. Selective region capture (focus on HUD and active window)
3. Differential screenshots (only changed regions)
4. Model quantization and optimization for faster inference
5. GPU-accelerated image processing

---

## REPRODUCTION INSTRUCTIONS

### Requirements

- Windows 10/11 (64-bit)
- Python 3.10+
- Local VLM server (LM Studio, Ollama, vLLM) with vision-language model
- 8GB+ RAM (16GB recommended for larger models)

### Setup

1. Install Python dependencies (none required - uses stdlib only)
2. Download and run VLM server:
   ```bash
   # Example with LM Studio
   # Load qwen3-vl-2b-instruct or similar model
   # Start server on port 1234
   ```
3. Configure parameters in script if needed (API URL, quality, sampling)
4. Run agent:
   ```bash
   python main.py
   ```

### Validation

Test individual tools before full operation:
```bash
python main.py --test click
python main.py --test type
```

Monitor dump folder for captured screenshots confirming perception.

---

## CONCLUSION

FRANZ demonstrates that coherent agent behavior can emerge from stateless architecture with externalized memory. By rejecting internal state persistence and embracing visible narrative as consciousness, the system achieves:

- **Transparency**: All cognitive state observable to human operators
- **Simplicity**: Minimal architecture with clear information flow
- **Theoretical grounding**: Operationalizes established concepts from cognitive science and philosophy
- **Practical capability**: Desktop automation through vision-language inference

The system's limitations (no long-term memory, reactive behavior, single-cycle context) are intrinsic to its design philosophy. These constraints create both challenges and opportunities for research into alternative cognitive architectures, human-AI alignment through shared state, and the nature of memory in intelligent systems.

FRANZ is not proposed as optimal for task performance, but as an experimental platform for exploring stateless intelligence, narrative-driven cognition, and transparent AI systems where human and machine occupy the same informational space.

---

## TECHNICAL SPECIFICATIONS SUMMARY

**Classification**: Experimental AI Agent Architecture  
**Codebase**: Single-file Python implementation (1000+ lines)  
**Dependencies**: Python standard library + Windows API  
**Model Requirements**: Vision-language model with tool calling support  
**Inference Mode**: Stateless, per-cycle independent requests  
**Memory Architecture**: External HUD text (0 persistent internal state)  
**Action Space**: 7 desktop automation primitives  
**Observation Space**: Full screen capture (configurable resolution)  
**Cycle Frequency**: 0.11-0.45 Hz (2.2-9 second cycles)  
**Safety**: None implemented (research prototype)  
**Platform**: Windows exclusive  
**License**: Not specified in source  

**Status**: Functional prototype for research and experimentation  
**Maturity**: Early-stage concept demonstration  
**Recommended Use**: Isolated research environments only

---

**END DATASHEET**
