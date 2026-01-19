# Technical Blog Writing Guide (Medium Focus)

This guide extends the main SKILL.md for technical blog posts, particularly "how I built" and developer-focused content on Medium.

---

## The "How I Built" Post Structure

Technical posts about personal projects, tools, or setups follow a specific pattern that works better than generic blog structure.

### Opening Hook (First 2-3 Sentences)

Skip generic intros. Start with ONE of these patterns:

| Hook Type | Pattern | Example |
|-----------|---------|---------|
| **The Problem** | State the frustration directly | "Deploying took 45 minutes. Every. Single. Time." |
| **The Result** | Lead with the win | "I cut our CI pipeline from 12 minutes to 90 seconds." |
| **The Surprise** | Unexpected discovery | "The slowest part of our app wasn't the database." |
| **The Stakes** | What was at risk | "We were burning $2,000/month on infrastructure we didn't need." |
| **The Constraint** | Limitation that drove creativity | "I had a weekend and zero budget to fix this." |

### Section Flow

**1. The Problem** (1-2 paragraphs)
- What wasn't working
- Why it mattered (time, money, sanity)
- What you tried before that didn't work

**2. The Vision** (1 paragraph)
- What "solved" would look like
- Constraints: time, budget, existing tools, team size

**3. Tech Stack & Why** (Bullet list + brief explanations)
- Each tool choice with ONE sentence justification
- Alternatives you considered and rejected (briefly)
- Version numbers where relevant

**4. The Build** (Main section - see detailed guidance below)
- Step-by-step with code snippets
- Pattern: What → Why → Code → Gotcha
- Include actual error messages you encountered

**5. What Actually Happened** (Honest reflection)
- What worked better than expected
- What was harder than expected
- What you'd do differently

**6. Try It Yourself** (Actionable)
- Prerequisites list
- Quick start (3-5 steps max)
- Link to repo/gist

**7. What's Next** (Brief, 2-3 sentences)
- Your roadmap or open questions

---

## Code Snippet Rules for Medium

### When to Use What

**Inline code (single backticks) for:**
- File names: `config.yaml`, `Dockerfile`
- Commands: `docker build`, `npm run dev`
- Variables/functions: `getUserById()`, `MAX_RETRIES`
- Short values: `timeout: 30`, `port 8080`

**Code blocks (triple backticks) for:**
- 2-10 lines of code
- Configuration snippets
- Terminal output
- Quick examples

**GitHub Gists for:**
- Complete functions (10+ lines)
- Full configuration files
- Code readers will copy verbatim
- When syntax highlighting is essential

### The Code-Context Pattern

Every code snippet needs context. Follow this pattern:

```
[1-2 sentences: What this does and why it matters]

[Code block - keep it focused]

[1 sentence: Key thing to notice, common mistake, or what happens next]
```

**Example applying this pattern:**

> The retry logic handles transient network failures without overwhelming the API:
>
> ```python
> def fetch_with_retry(url, max_attempts=3):
>     for attempt in range(max_attempts):
>         try:
>             return requests.get(url, timeout=10)
>         except requests.Timeout:
>             if attempt == max_attempts - 1:
>                 raise
>             time.sleep(2 ** attempt)  # Exponential backoff
> ```
>
> The exponential backoff (`2 ** attempt`) is crucial—linear retries will still hit rate limits.

### Code Length Guidelines

| Lines | Approach |
|-------|----------|
| 1-3 | Inline in paragraph or small block |
| 4-15 | Code block with context |
| 16-30 | Code block, but consider splitting |
| 30+ | Gist or link to repo, show key excerpt |

### Comment Philosophy

**Comment the WHY, not the WHAT:**

```javascript
// BAD - States the obvious
const users = await getUsers(); // Get users from database

// GOOD - Explains intent or non-obvious behavior
// Fetching all users is fine here - we cap organizations at 50 members
const users = await getUsers();
```

```python
# BAD
x = x + 1  # Increment x

# GOOD  
# Rate limit: API allows 100 requests/minute, we batch in groups of 10
batch_size = 10
```

---

## Technical Credibility

### Establishing Authority Without Being Preachy

| Do This | Avoid This |
|---------|------------|
| "After running this in production for 6 months..." | "As an expert in distributed systems..." |
| "This reduced our error rate from 12% to 0.3%" | "This is the correct way to do it" |
| "I tried Redis, Memcached, and a local cache before this" | "You should always use..." |
| "Here's what the docs don't mention" | "Most developers don't understand..." |
| "For our scale (~10K requests/hour), this worked" | "This will work for everyone" |

### When to Be Direct vs. Hedge

**Be direct when:**
- Sharing YOUR results ("This saved us 4 hours/week")
- Describing what YOU built ("The service handles X")
- Giving concrete steps ("Run `docker-compose up`")
- Stating facts ("Redis stores data in memory")

**Hedge when:**
- Generalizing to others ("This might help if you're facing...")
- Comparing tools ("For our use case, X fit better than Y")
- Making predictions ("You'll likely see improvement in...")
- Discussing trade-offs ("The downside is...")

---

## Audience Calibration for Technical Posts

### Know Your Reader

Before writing, answer:
1. What do they already know? (Don't explain basics they know)
2. What's unfamiliar? (Define those terms naturally)
3. What problem are THEY trying to solve?
4. Will they skim or read deeply?

### Calibration by Audience Type

**For General Developers:**
- Explain domain-specific terms
- More context on "why this matters"
- Analogies to familiar concepts
- Fewer assumptions about tooling

**For Specialists (same domain as you):**
- Skip basics they already know
- Go deeper on the interesting parts
- Include edge cases and gotchas
- Reference shared knowledge ("You know how X always...")

**For Mixed Audiences:**
- Lead with outcomes (everyone cares)
- Layer depth: overview first, then details
- Use expandable sections or "skip if you know X" markers
- Link to basics rather than explaining inline

### Defining Terms Naturally

**Awkward:**
> "gRPC (Google Remote Procedure Call) is a high-performance, open-source 
> universal RPC framework initially developed by Google. It uses HTTP/2 
> for transport and Protocol Buffers for serialization..."

**Natural:**
> "We switched from REST to gRPC—basically a faster way for services to 
> talk to each other. The speed boost comes from binary serialization 
> instead of JSON."

**For readers who need more:**
> "We switched from REST to gRPC (here's a good explainer if you're new to it). 
> The short version: it's faster because it uses binary instead of JSON."

---

## Medium-Specific Formatting

### Structure for Scannability

Technical readers often skim first, then read. Help them:

- **TL;DR at the top**: Result + repo link in first 2 paragraphs
- **Clear headers**: Make each section's purpose obvious
- **Code as landmarks**: Readers scan for code blocks
- **Bold key points**: For the skim-readers
- **Short paragraphs**: 2-4 sentences max

### Visual Elements

**Use diagrams for:**
- Architecture (how components connect)
- Data flow (what happens when X)
- Before/after comparisons
- Decision trees

**Use screenshots for:**
- UI changes
- Error messages (the actual ones you saw)
- Dashboard/metrics results
- Terminal output that's hard to reproduce

**Skip visuals when:**
- Text explains it clearly
- The visual would be generic/obvious
- You're padding for length

### Medium Code Block Tips

- Triple backticks work but no syntax highlighting
- For highlighting, embed GitHub Gists
- Test how code looks on mobile (horizontal scroll can break)
- Keep line lengths reasonable (~80 chars)

---

## Common Technical Blog Mistakes

### The Documentation Trap

Writing a blog like it's documentation:

**❌ Bad:**
> "Step 1: Install Docker. Step 2: Clone the repository. Step 3: Run `docker-compose up`. 
> Step 4: Open your browser..."

**✅ Better:**
> "Assuming you have Docker, the interesting part starts after `docker-compose up`. 
> That's when the sync service kicks in and..."

Skip the obvious steps. Link to setup docs. Get to the interesting part.

### The Wall of Code

Dumping code without context:

**❌ Bad:**
> Here's the implementation:
> [50 lines of code]

**✅ Better:**
> Here's the core of it—the part that actually does the work:
> [15 lines of the key function]
> 
> The full implementation handles error cases and logging 
> ([see the complete file here](link)).

### The Disclaimer Overload

Over-hedging until nothing is said:

**❌ Bad:**
> "This approach might work for some cases, though there are certainly other valid 
> approaches, and this is just my experience, which may not apply to everyone, 
> and your mileage may vary..."

**✅ Better:**
> "This worked for our team of 5 with a monorepo. If you're running microservices 
> or have a larger team, you might need to adjust the batch size."

### The Premature Abstraction

Showing over-engineered code:

**❌ Bad:**
> Showing your fully abstracted, pattern-heavy, refactored production code

**✅ Better:**
> "Here's the working version that got us unblocked. I've since cleaned it up, 
> but the ugly version taught me more."

Readers learn more from messy-but-working than elegant-but-opaque.

### The Missing "Why"

Showing what without explaining why:

**❌ Bad:**
> "We use a message queue between the services."

**✅ Better:**
> "We added a message queue after the third time our API crashed from traffic spikes. 
> Now bursts get absorbed instead of taking everything down."

---

## The Build Section: Detailed Guidance

This is the meat of technical posts. Structure each step as:

### The Step Pattern

```
## [What You're Building/Fixing]

[1-2 sentences: What problem this step solves]

[Code block]

[Explanation of key parts]

[Gotcha or thing that tripped you up]
```

### Example Applying the Pattern

> ## Setting Up the Worker Queue
>
> The API was timing out because PDF generation took 30+ seconds. Moving it 
> to a background worker fixed the timeout and let us scale generation separately.
>
> ```python
> # worker.py
> from redis import Redis
> from rq import Queue
>
> redis_conn = Redis(host='localhost', port=6379)
> queue = Queue('pdf', connection=redis_conn)
>
> def process_pdf_job(document_id):
>     doc = fetch_document(document_id)
>     pdf = generate_pdf(doc)
>     upload_to_s3(pdf)
>     notify_user(doc.user_id)
> ```
>
> The `notify_user` at the end is important—without it, users kept refreshing 
> wondering if it worked. A simple email with the download link cut our 
> support tickets by 60%.
>
> **Gotcha**: I initially ran workers on the same box as the API. Under load, 
> they competed for memory and both slowed down. Separate instances solved it.

### Showing Errors and Fixes

Include actual errors you hit:

> When I first ran this, I got:
> ```
> ConnectionRefusedError: [Errno 111] Connection refused
> ```
>
> Turns out Redis wasn't accepting connections from Docker's network. 
> Adding `bind 0.0.0.0` to `redis.conf` fixed it—but don't do this in production 
> without proper auth.

---

## Wrapping Up Technical Posts

### What Works for Endings

**The Honest Reflection:**
> "This isn't perfect. The sync still fails about 1% of the time, and I haven't 
> figured out why. But it's running, it's saving us time, and that's enough for now."

**The Invitation:**
> "If you've solved the [specific problem] differently, I'd love to hear about it. 
> Still figuring out the best approach for [open question]."

**The Teaser:**
> "Next up: making this work across multiple environments. That's a whole other mess."

### What Doesn't Work

- Summarizing what you already said
- Generic "hope this helps" closings
- Asking for likes/follows (feels desperate)
- Abrupt endings with no closure

---

## Quick Reference: Technical Post Checklist

### Before Publishing

**Content:**
- [ ] Opens with hook, not throat-clearing
- [ ] Problem is clearly stated in first 2 paragraphs
- [ ] Every code block has context (before) and insight (after)
- [ ] Included at least one "what went wrong" or gotcha
- [ ] Repo/gist link provided for full code

**Credibility:**
- [ ] Specific numbers where possible (not "improved performance")
- [ ] Version numbers for tools/libraries
- [ ] Acknowledged limitations or trade-offs
- [ ] No unsupported claims or hype words

**Format:**
- [ ] Code blocks are reasonable length (not walls)
- [ ] Headers make sense when skimmed
- [ ] Terms are defined naturally when first used
- [ ] Checked how it looks on mobile

**Human Feel:**
- [ ] Shows your thinking, not just the result
- [ ] Includes a personal observation or opinion
- [ ] Honest about what you don't know
- [ ] Sounds like you explaining to a colleague
