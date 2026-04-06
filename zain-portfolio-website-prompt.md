# Portfolio Website — Complete Build Prompt
# For: Zain Raza Jafri — Cloud & DevOps Engineer
# Deploy: Vercel

---

## YOUR TASK

Build a complete, production-ready personal portfolio website for Zain Raza Jafri, a Cloud & DevOps Engineer. This will be deployed on Vercel.

**Stack decision: use only what is needed.** If React alone (Vite + React) is sufficient, use that — do not add a backend or database unless a feature genuinely requires it. The only feature that may need a backend is the contact form: for that, prefer a frontend-only solution (EmailJS or Formspree) over spinning up a server and database. Only introduce a backend (e.g. Next.js API route) and database (MongoDB Atlas) if you determine it is clearly necessary. Start with the simplest stack that delivers the full design.

The website must be visually stunning, modern, and accurately represent a senior-level Cloud & DevOps Engineer. Every piece of content must come from the data below — do not invent, assume, or add placeholder content. If something is marked internal or not linked, display it as such.

Do not stop until the entire project is complete, runnable, and deployable. Deliver all files.

---

## PERSONAL INFORMATION

```
Name:       Zain Raza Jafri
Title:      Cloud & DevOps Engineer | AWS | Terraform | Docker & CI/CD | Infrastructure Automation
Location:   Lahore, Pakistan
Email:      zainjafri4@gmail.com
LinkedIn:   https://linkedin.com/in/zainjafri4
GitHub:     https://github.com/zainjafri4
```

**Professional summary (use this as the basis for the About section, do not copy word for word — make it flow naturally on the page):**

Cloud & DevOps Engineer with focused cloud and infrastructure experience, backed by solid backend engineering foundations built over 3+ years of production experience with Node.js and the MERN stack. Works hands-on with Linux systems, Docker containerization, GitHub Actions CI/CD pipelines, Terraform Infrastructure as Code, and AWS services including EC2, ECS, ECR, Lambda, S3, VPC, IAM, KMS, and CloudWatch. Has experience provisioning and managing production environments from scratch, including handling real-time incident response on live systems. On the backend side: scalable REST APIs, real-time services with Socket.io, and microservices-based HRM systems. Understands not just the infrastructure, but also the applications running on it — that combination is the differentiator.

---

## TECH STACK FOR THE WEBSITE

Choose the minimal stack needed. Guidance below:

```
Framework:       React + Vite (preferred if no SSR needed) OR Next.js 15 (if SSR/API routes needed)
Language:        TypeScript
Styling:         Tailwind CSS v4
Animations:      Framer Motion v12
UI Components:   Shadcn/ui (as base) — customised heavily, do not use defaults as-is
Icons:           Lucide React + React Icons (for brand icons: AWS, Docker, etc.)
Fonts:           Geist Sans (headings), Geist Mono (code/terminal elements)
Contact form:    EmailJS (frontend-only, no backend required) — PREFERRED
                 Only use a backend + DB if EmailJS is insufficient for the requirement
Deployment:      Vercel (auto-detects React/Vite/Next.js — no code changes or special config needed for Vercel)
```

---

## DESIGN DIRECTION — READ THIS CAREFULLY

### Theme
- **Dark mode by default.** Provide a light mode toggle but dark is primary.
- The aesthetic: a premium dark tech portfolio — not a generic bootcamp grad portfolio. Think senior engineer who knows what they're doing.

### Color Palette
```
Background primary:   #050709  (near black, very deep)
Background secondary: #0D1117  (GitHub dark — cards, sections)
Background elevated:  #161B22  (card surfaces, glassmorphism base)
Accent primary:       #2C5364  (deep teal — matches the GitHub profile theme)
Accent secondary:     #58A6FF  (electric blue — for highlights, links, glow)
Accent tertiary:      #FF9900  (AWS orange — used sparingly, for AWS-specific elements only)
Text primary:         #E6EDF3
Text secondary:       #8B949E
Border/divider:       #21262D
Gradient (hero):      from #0F2027 via #203A43 to #2C5364
```

### Typography
```
Headings:     Geist Sans, bold/black weight, large — think 64px+ hero, 48px section titles
Subheadings:  Geist Sans, medium weight
Body:         Geist Sans, regular, 16-18px, generous line height
Code/terminal: Geist Mono — used for terminal blocks, command snippets, tech labels
```

### Design Trends to Apply (April 2026 standards)
1. **Bento grid layout** for the Skills and Stats sections — asymmetric grid cards of varying sizes
2. **Glassmorphism** for cards — `backdrop-blur`, subtle border, slight transparency over gradient backgrounds
3. **Mesh gradient hero** — animated gradient mesh background in the hero using CSS or a canvas element
4. **Scroll-triggered animations** — every section animates in on scroll using Framer Motion's `whileInView`. Nothing is static.
5. **Split text animation** for the hero heading — each word or character animates in with staggered delay
6. **Terminal aesthetic** — the malware incident section and the "What I do" section use a terminal/code block visual style. This is highly relevant for a DevOps engineer.
7. **Magnetic cursor effect** on CTA buttons — subtle, not gimmicky
8. **Gradient text** on key phrases — use `bg-clip-text` with the teal-to-blue gradient
9. **Noise texture overlay** — very subtle grain/noise CSS overlay on the hero background for depth
10. **Bold oversized typography** in the hero — the name should dominate the viewport
11. **Floating nav** — glassmorphism navbar that appears after scroll, hidden initially
12. **Horizontal scroll** within the DevOps Labs section for the project cards
13. **Number counters** — animate stats (3+, 8+, 5, etc.) counting up when they enter the viewport

### What this portfolio must NOT look like
- A template. Every section should feel designed for Zain specifically.
- Bootstrap or default Tailwind. Push the design.
- Overloaded. White space is intentional. Less is more.
- Junior. Every word and design choice should signal seniority.

---

## SECTIONS — BUILD EVERY ONE OF THESE

### 1. NAVBAR

Fixed at top, transparent initially. After 80px scroll: glassmorphism background (`backdrop-blur-md`, dark semi-transparent bg, thin bottom border).

Links:
```
About | Experience | Projects | Skills | Contact
```

Right side: Theme toggle (dark/light icon), "Download Resume" button (accent teal, small, links to a PDF — use `/resume.pdf` as the path, user will drop the PDF there).

On mobile: hamburger menu, full-screen overlay nav.

---

### 2. HERO SECTION

Full viewport height. Mesh gradient background (animated, slow-moving).

**Layout:**
- Left side (55%): Text content
- Right side (45%): Profile photo (top) + Animated terminal window (below)

**Profile photo (right side, top):**
The user's actual photo will be provided as `zain.jpg` alongside this prompt. Use it here as a circular or rounded-square image, ~220px diameter, with a glowing teal ring border (`box-shadow` or `ring` in Tailwind using accent color). Position it prominently at the top of the right column. Do not use a placeholder silhouette — the image file will be present. Reference it as `/zain.jpg` (placed in `public/`).

**Text content (left):**

Small label above the name (styled like a terminal prompt):
```
$ whoami
```

Main heading (split text animation, each word fades+slides in with stagger):
```
Zain Raza Jafri
```
Name in white, massive (clamp between 56px and 96px).

Below the name, a typing animation cycling through:
```
Cloud & DevOps Engineer
AWS Infrastructure Specialist
Terraform & IaC Practitioner
Docker & CI/CD Architect
Production Incident Responder
```

Below the typing animation, one line of descriptive text:
```
3+ years full stack engineering → now building and operating cloud infrastructure from scratch.
```

**Two CTA buttons:**
```
→ View My Work     (primary, teal/blue gradient, magnetic hover effect)
→ Contact Me       (secondary, ghost/outline style)
```

**Social links row (icon only with hover tooltip):**
LinkedIn · GitHub · Email

**Animated terminal window (right side):**

Style: macOS-style terminal window with traffic lights (red/yellow/green circles), dark background, monospace font, green text for the "output".

Animate a sequence typing out line by line (use a typing animation with realistic delays):
```
$ terraform init
✓ Initializing provider plugins...
✓ Terraform has been successfully initialized.

$ terraform apply -var="my_ip=xx.xx.xx.xx/32"
  + aws_vpc.main              (10.0.0.0/16)
  + aws_subnet.public         (10.0.1.0/24)
  + aws_subnet.private        (10.0.2.0/24)
  + aws_instance.bastion      (t3.micro)
  + aws_nat_gateway.main
Apply complete! 5 added, 0 changed, 0 destroyed.

$ docker ps
CONTAINER ID   IMAGE          STATUS
a1b2c3d4e5f6   web:latest     Up 2 hours (healthy)
f5e4d3c2b1a0   redis:7        Up 2 hours (healthy)

$ echo "Infrastructure is live."
Infrastructure is live.
```

After the sequence completes, loop with a blinking cursor.

**Scroll indicator** at bottom center: animated arrow pointing down.

---

### 3. MARQUEE / TICKER (between Hero and About)

A full-width horizontal scrolling ticker (infinite loop, slow) with tech names separated by `·`:

```
AWS · Terraform · Docker · GitHub Actions · Linux · Nginx · Node.js · NestJS · ECS · ECR · IAM · VPC · CloudWatch · KMS · CI/CD · Kubernetes · Python · TypeScript · MongoDB · PostgreSQL · Redis ·
```

Style: very subtle, small caps, muted text color, thin top/bottom border. This adds movement and acts as a visual separator.

---

### 4. ABOUT SECTION

**Left side:** Headshot placeholder (circular, with a teal ring glow border — user will replace with actual photo at `/public/zain.jpg`). Below the photo: location badge (`📍 Lahore, Pakistan`).

**Right side:** Two paragraphs. Write these naturally — not copied from the summary above. Capture the real story:

Paragraph 1: Cloud & DevOps Engineer focused on AWS infrastructure from scratch. Came from 3+ years of backend engineering (Node.js, MERN, microservices) which means understanding not just how to provision the infrastructure but what's actually running on it. That combination is rare.

Paragraph 2: Has provisioned 5 AWS environments from scratch, maintained 8+ production applications, and handled real production incidents including tracing and eradicating persistent crypto-mining malware from live systems. Works across the full deployment lifecycle: VPC design, containerisation, CI/CD pipelines, monitoring, and incident response.

**Stats row (animated counters, count up on scroll):**

```
3+   Years of Production Experience
8+   Production Applications Maintained
5    AWS Environments Provisioned from Scratch
2    Days to Eradicate Live Production Malware
```

Each stat: large number with accent color, label below in muted text.

---

### 5. INCIDENT HIGHLIGHT (standalone section — IMPORTANT)

This section is unique to this portfolio. Give it a dark, dramatic treatment.

**Section header:**
```
Production Incident
```
Subtitle: `DeveloperTag · December 2025`

**Layout:** Full-width dark card with a subtle red/orange warning glow on the border (use `#FF4444` at very low opacity). Inside: a "terminal incident report" styled block.

Content:
```
INCIDENT REPORT
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Status:     RESOLVED ✓
Severity:   Critical (CPU 110%, containers dying)
Duration:   2 days of forensic investigation
System:     Live production · DeveloperTag

SYMPTOMS
  › CPU spiked to 110% on production containers
  › Containers dying unexpectedly
  › System unusable during spikes

FAILED REMEDIATION ATTEMPTS
  › Container restarts          — no effect
  › Full image rebuilds         — no effect
  › npm package overrides       — no effect
  › Standard malware scans      — no detections

ROOT CAUSE IDENTIFIED
  › Malicious layers embedded in Docker build cache
  › Survived all conventional cleanup methods
  › Invisible to container-level inspection

RESOLUTION
  › Systematic forensic investigation of build cache layers
  › Identified and purged infected cache entries
  › Full eradication confirmed — zero downtime maintained

LESSON
  › Docker build cache is a persistent attack surface
  › Layer-by-layer inspection required for cache-layer threats
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

Animate each line appearing with a slight delay as the user scrolls into view, like a terminal printing output.

Below the terminal block: a small text note in muted color:
```
This incident shaped how I think about container security. The build cache is not just a performance tool — it's a persistent surface that outlives containers and images.
```

---

### 6. EXPERIENCE SECTION

Title: `Experience`

**Layout:** Vertical timeline. Left side is the timeline spine (thin teal line with dot markers). Right side is the experience card.

Display in this exact order (most recent first):

---

**Cloud & DevOps Engineer (AWS)**
DeveloperTag · December 2025 – Present · Lahore, Pakistan

Bullets:
- Designed and maintained CI/CD pipelines using GitHub Actions integrated with AWS, fully automating build, test, and production deployments — eliminating manual SSH/SCP workflows and saving ~2–3 hours per release cycle
- Deployed and managed containerised workloads on Amazon EC2 and ECS, standardising Node.js application deployments using Docker multi-stage builds with non-root execution for improved security posture
- Led an active security incident response — traced persistent crypto-mining malware that survived container restarts, image deletions, and npm overrides; identified root cause as malicious layers in Docker build cache and fully eradicated the threat
- Diagnosed and resolved critical CPU spikes (110% utilisation) and container OOM crashes on production; implemented rollback procedures and zero-downtime deployment strategies
- Right-sized AWS infrastructure using Cost Explorer & Compute Optimizer, downgrading an over-provisioned EC2 instance post-incident and reducing ongoing cloud spend
- Managed infrastructure using Terraform, defining EC2, VPC, and IAM resources as code for repeatable and auditable provisioning
- Set up AWS CodePipeline alongside GitHub Actions for select workflows, integrating CodeBuild and CodeDeploy for fully managed build and deployment automation

Tags: `AWS` `Docker` `GitHub Actions` `Terraform` `ECS` `EC2` `CodePipeline` `CI/CD`

---

**Cloud & DevOps Engineer**
Max ERP · January 2025 – December 2025 · Lahore, Pakistan

Bullets:
- Containerised Node.js applications using Docker and contributed to CI/CD workflows, improving deployment consistency and reducing manual release effort across multiple environments
- Implemented secure AWS configurations including IAM roles, VPC isolation, and security group rules; integrated CloudWatch + SNS for real-time monitoring and alerting
- Set up and managed Nginx reverse proxy configurations on EC2 instances to route traffic across multiple services, improving reliability and enabling zero-downtime deployments
- Supported application deployments using Docker Compose multi-service stacks on AWS EC2, coordinating backend, frontend, and database containers
- Used Terraform to manage infrastructure as code for AWS environments, keeping infrastructure changes version-controlled and consistent

Tags: `Docker` `AWS EC2` `Nginx` `Terraform` `CloudWatch` `IAM`

---

**Software Engineer**
Max ERP · September 2023 – December 2025 · Lahore, Pakistan

Bullets:
- Developed and integrated RESTful APIs and a Socket.io real-time server for a multi-branch HRM platform used by thousands of users across enterprise clients
- Built core HRM microservices modules: Invoice Management, Multi-Branch Access Control, Help Desk, and Bulk Import
- Designed and implemented RBAC and multi-branch permission logic for complex organisational hierarchies
- Collaborated with a cross-functional team using Git workflows, PR reviews, and code reviews to maintain code quality

Tags: `Node.js` `Socket.io` `REST APIs` `RBAC` `Microservices` `PostgreSQL`

---

**Full Stack & DevOps Engineer**
BytePark Solutions · January 2023 – September 2023 · Lahore, Pakistan

Bullets:
- Provisioned 5 AWS environments from scratch using Terraform (IaC) across EC2, EBS, S3, ECS, ECR, and Lambda — ensuring consistent, repeatable, and secure infrastructure
- Containerised and deployed applications on Amazon ECS and ECR; managed IAM users, roles, and KMS encryption policies enforcing least-privilege access control
- Designed VPC architectures including subnets, Internet Gateways, route tables, security groups, and NACLs for secure, isolated multi-tier application environments
- Configured CloudWatch dashboards and SNS alerts for proactive monitoring of application health and performance

Tags: `AWS` `Terraform` `ECS` `ECR` `VPC` `KMS` `IAM` `CloudWatch`

---

Each experience card: glassmorphism styling, tag pills in accent color, subtle left border in teal matching the timeline.

---

### 7. PROJECTS SECTION

Title: `Projects`

**Sub-heading:** `Featured Work`

Two layout tiers:

#### Tier 1 — Featured Projects (large cards, side by side)

**Project 1: ChatHub**

Description:
Production-grade real-time chat application built with the MERN stack and Socket.io, deployed end-to-end on AWS with a proper CI/CD pipeline, infrastructure as code, and observability baked in from day one.

What it includes:
- Real-time messaging with Socket.io — typing indicators, online presence, read receipts
- JWT authentication with refresh token rotation
- Group chats, file uploads, message reactions
- Nginx reverse proxy on AWS EC2 handling all traffic on port 80
- GitHub Actions pipeline deploying to ECS on every push
- Terraform managing the entire AWS infrastructure as code
- Prometheus metrics for backend observability

Tech tags: `MERN` `Socket.io` `AWS ECS` `GitHub Actions` `Terraform` `Nginx` `Prometheus` `JWT`

Access: Public on GitHub → link to `https://github.com/zainjafri4` (user will update to direct repo link)
Status badge: `Live · Public`

---

**Project 2: E-Commerce Platform**

Description:
Full-featured e-commerce backend with complete product lifecycle management, deployed on AWS ECS via AWS Pipeline for automated deployments.

What it includes:
- Product catalog, cart management, order processing
- JWT-based authentication with refresh token rotation
- MongoDB backend deployed on ECS via AWS Pipeline
- RESTful API architecture

Tech tags: `Node.js` `Express.js` `MongoDB` `JWT` `AWS ECS` `AWS Pipeline`

Access: Public on GitHub → link to `https://github.com/zainjafri4`
Status badge: `Public`

---

#### Tier 2 — Internal Projects (smaller cards in a grid, shown as confidential)

Show these in a 2x2 grid with a "confidential/internal" treatment (slightly muted, with a lock icon):

**Max HRM** · Monolithic multi-tenant HRM system serving thousands of enterprise users across multiple branches. Built Invoice Management, Multi-Branch Access Control, Help Desk, and Bulk Import modules. RBAC + multi-branch permission logic.
Tags: `Node.js` `Socket.io` `RBAC` `Multi-tenant` `REST APIs`
Badge: `🔒 Internal · Production`

**Max Invoice** · Microservice multi-tenant invoicing system.
Tags: `Node.js` `Microservices` `Multi-tenant`
Badge: `🔒 Internal · Production`

**Max Inventory** · Microservice multi-tenant inventory management system.
Tags: `Node.js` `Microservices` `Multi-tenant`
Badge: `🔒 Internal · Production`

**Max Payroll** · Microservice multi-tenant payroll processing system.
Tags: `Node.js` `Microservices` `Multi-tenant`
Badge: `🔒 Internal · Production`

Small note below the internal grid:
```
Internal projects are under NDA. Architecture details available on request.
```

---

#### Tier 3 — Cloud & DevOps Labs (horizontal scroll carousel)

Sub-heading: `DevOps Labs · AWS Architecture Portfolio`

Small description: `Hands-on AWS architecture projects — each built from scratch, fully documented with architecture diagrams and step-by-step verification.`

Horizontal scroll row of cards (scroll on desktop with arrow buttons + mouse drag, scroll natively on mobile):

**Lab 01: Custom VPC — Public/Private Subnets, NAT Gateway & Bastion Host**
Pattern: Network isolation + secure admin access
Services: `VPC` `EC2` `NAT Gateway` `IGW` `Route Tables` `Security Groups`
Key detail: Security group referencing (SG-to-SG, not CIDR) · SSH agent forwarding · Proven NAT via curl from private subnet

**Lab 02: Application Load Balancer + EC2 Target Groups**
Pattern: High availability + multi-AZ traffic distribution
Services: `ALB` `EC2` `Target Groups` `Health Checks` `Security Groups`
Key detail: Security group chaining — EC2 only accepts traffic from ALB SG, never from internet directly · EC2 provisioned with Nginx via user-data

**Lab 03: Serverless REST API — API Gateway, Lambda, DynamoDB**
Pattern: Serverless backend with persistent NoSQL storage
Services: `API Gateway` `Lambda` `DynamoDB` `IAM`
Key detail: Least-privilege IAM (inline policy scoped to single table ARN + single action) · Lambda proxy integration · CORS at both API GW and Lambda level

**Lab 04: Terraform EC2 + Nginx with cloud-init**
Pattern: Infrastructure as Code — zero manual steps after terraform apply
Services: `Terraform` `EC2` `Security Groups` `cloud-init`
Key detail: SSH restricted to `var.my_ip` (no default — fails at plan if unset) · cloud-init for server config at boot · Full teardown with terraform destroy

**Lab 05: Docker Flask + Redis Counter**
Pattern: Multi-container application with persistent state
Services: `Docker` `Docker Compose` `Flask` `Redis`
Key detail: Health checks with `condition: service_healthy` · Redis AOF persistence (counter survives restarts) · Named volumes · python:3.12-slim

**Lab 06: NGINX on EC2 with Custom Domain (Route 53)**
Pattern: DNS management + web serving
Services: `EC2` `Nginx` `Route 53` `Elastic IP`
Key detail: Elastic IP prevents DNS breakage on EC2 stop/start · A record at apex domain

Each card: dark glassmorphism, teal top border accent, pattern badge, service tags, key insight in smaller muted text.

---

### 8. SKILLS SECTION

Title: `Skills & Stack`

**Layout: Bento Grid** — asymmetric cards of different sizes. Desktop: 4-column grid. Mobile: 2-column or 1-column.

Design each bento card with a different size and visual weight. Use icons (React Icons for brand icons like AWS, Docker, etc.). Subtle animated gradient background on hover per card.

**Bento cards:**

Card 1 (large, spans 2 columns): **Cloud & Infrastructure**
AWS (EC2, ECS, ECR, EBS, S3, Lambda, IAM, VPC, CloudWatch, Compute Optimizer) · Terraform · CloudFormation
Icon: AWS logo prominent
Color accent: AWS orange (#FF9900) very subtle

Card 2 (normal): **Containers & CI/CD**
Docker · Docker Compose · Multi-stage Builds · GitHub Actions · AWS CodePipeline · CodeBuild · CodeDeploy

Card 3 (normal): **Security & Networking**
IAM Policies · KMS Encryption · VPC Isolation · Security Group Chaining · Nginx · Docker Hardening · Malware Incident Response

Card 4 (small): **Observability**
CloudWatch · SNS Alerts · Prometheus · Cost Explorer · Compute Optimizer

Card 5 (normal): **Backend**
Node.js · NestJS · Express.js · Django

Card 6 (small): **Languages**
JavaScript · TypeScript · Python · Bash

Card 7 (normal): **Databases**
PostgreSQL · MySQL · MongoDB · Redis

Card 8 (large, spans 2 columns): **APIs & Architecture**
RESTful APIs · Socket.io · WebSockets · Microservices · Multi-tenant Systems · OpenAI API · Stripe API · RBAC / ABAC

---

### 9. ACHIEVEMENTS SECTION

Title: `Key Achievements`

Four cards in a 2x2 grid. Each card: glassmorphism, numbered (01-04), with an icon and metric.

**Achievement 01 — Malware Eradication**
Icon: Shield/warning icon
Metric: `2 Days`
Title: Eradicated Persistent Crypto-Mining Malware
Detail: Traced malware surviving container restarts, image deletions, and npm overrides. Root-caused to malicious layers embedded in Docker build cache. Fully eradicated from live production without downtime at DeveloperTag.

**Achievement 02 — CI/CD Automation**
Icon: Rocket/pipeline icon
Metric: `~2–3 hrs saved per release`
Title: Automated End-to-End Deployments
Detail: Replaced manual SSH/SCP → docker-compose workflows with GitHub Actions CI/CD pipelines, eliminating human error from production deployments across all release cycles.

**Achievement 03 — Cost Optimisation**
Icon: Chart/money icon
Metric: `Direct cost reduction`
Title: AWS Cost Reduction via Right-Sizing
Detail: Used Cost Explorer & Compute Optimizer to identify over-provisioned infrastructure post-incident. Downgraded EC2 instance from medium to small after confirming CPU had stabilised under 1%.

**Achievement 04 — Scale**
Icon: Server/cloud icon
Metric: `8+ applications · 5 environments`
Title: Deployed & Maintained Production Infrastructure
Detail: Provisioned 5 AWS environments from scratch and maintained 8+ production systems — handling everything from VPC design to containerisation, monitoring, and rollback procedures.

---

### 10. CONTACT SECTION

Title: `Get in Touch`

Subtitle: `I build and operate cloud infrastructure for production systems. If you have an infrastructure challenge or want to talk DevOps, reach out.`

**Layout:** Two columns. Left: contact info + social links. Right: contact form.

**Contact info (left):**
```
📧  zainjafri4@gmail.com
📍  Lahore, Pakistan
🔗  linkedin.com/in/zainjafri4
🐙  github.com/zainjafri4
```

**Contact form (right):**
Fields:
- Name (required)
- Email (required, validated)
- Subject (required)
- Message (required, textarea)
- Send button (full width, teal gradient, loading state while submitting)

On submit: POST to `/api/contact` → saves to MongoDB Atlas → sends email via Nodemailer to zainjafri4@gmail.com → shows success/error toast.

Success message: `Message received. I'll get back to you within 24 hours.`

---

### 11. FOOTER

Simple, clean.

Left: `Zain Raza Jafri` · `Cloud & DevOps Engineer`

Center: nav links (same as navbar)

Right: social icons (LinkedIn, GitHub, Email)

Bottom line (very small, muted):
```
Built with Next.js · Deployed on Vercel
```

No copyright year needed.

---

## CONTACT FORM IMPLEMENTATION

Use **EmailJS** (frontend-only) as the default — no backend or database required:
- Sign up at emailjs.com, create a service + template
- Use `@emailjs/browser` npm package to send directly from React
- Template variables: `from_name`, `from_email`, `subject`, `message`
- Sends to zainjafri4@gmail.com
- Expose only the public key in the frontend (safe to commit)
- Store Service ID, Template ID, and Public Key in `.env` prefixed with `VITE_` (or `NEXT_PUBLIC_` if using Next.js)

If for any reason EmailJS is insufficient, fall back to a Next.js API route + Nodemailer. Only do this if genuinely needed.

---

## FILE STRUCTURE

```
portfolio/
├── app/
│   ├── layout.tsx               # Root layout, fonts, theme provider
│   ├── page.tsx                 # Main page (all sections assembled)
│   ├── globals.css              # Global styles, CSS variables, noise texture
│   └── api/
│       └── contact/
│           └── route.ts         # Contact form API route
├── components/
│   ├── Navbar.tsx
│   ├── Hero.tsx                 # Includes terminal animation
│   ├── Marquee.tsx
│   ├── About.tsx
│   ├── IncidentHighlight.tsx    # The malware incident section
│   ├── Experience.tsx           # Timeline
│   ├── Projects.tsx             # All three tiers
│   ├── Skills.tsx               # Bento grid
│   ├── Achievements.tsx
│   ├── Contact.tsx
│   ├── Footer.tsx
│   └── ui/                      # Reusable UI primitives (button, card, badge, etc.)
├── lib/
│   ├── mongodb.ts               # MongoDB connection
│   ├── mailer.ts                # Nodemailer setup
│   └── utils.ts                 # cn() utility, helpers
├── hooks/
│   ├── useScrollAnimation.ts    # Framer Motion scroll helpers
│   └── useCounter.ts            # Animated number counter hook
├── public/
│   ├── zain.jpg                 # Placeholder — user replaces with actual photo
│   └── resume.pdf               # Placeholder — user replaces with actual resume
├── types/
│   └── index.ts                 # TypeScript types
├── .env.local.example           # Template: MONGODB_URI, EMAIL_USER, EMAIL_PASS, NEXT_PUBLIC_SITE_URL
├── next.config.ts
├── tailwind.config.ts
├── tsconfig.json
└── package.json
```

---

## ANIMATIONS — DETAILED SPECS

### Global scroll behavior
Every section uses `whileInView` with `viewport={{ once: true, margin: "-100px" }}`. Default: fade up (y: 40 → 0, opacity: 0 → 1, duration: 0.6s, ease: easeOut).

### Hero
- Name: staggered character-by-character reveal (stagger: 0.04s per character)
- Terminal: typewriter effect with realistic per-character delays (human typing speed variation)
- Background mesh: CSS `@keyframes` slow rotation of gradient positions, 20s loop
- CTA buttons: magnetic effect — on mousemove, button follows cursor slightly (max 8px offset)
- Scroll indicator: CSS bounce animation

### Incident Highlight section
- Terminal lines: appear one by one with a 150ms delay between each line
- Separator lines (`━━━`) draw from left to right
- The `RESOLVED ✓` text pulses green briefly on entry

### Experience
- Timeline spine draws downward as user scrolls (use Framer Motion's `scaleY` on scroll progress)
- Cards slide in from right with stagger

### Stats counters (About section)
- Use `react-countup` or a custom hook — numbers count up from 0 to target when in viewport

### Bento grid (Skills)
- Subtle scale on hover (1.0 → 1.02)
- Gradient overlay shifts on hover (mouse position tracking)
- Individual cards stagger in on scroll

### Project cards
- Flip effect on hover (front: project info, back: tech stack detail) — optional for Tier 1 cards
- Horizontal scroll carousel: drag-to-scroll with Framer Motion `drag="x"` + `dragConstraints`

---

## RESPONSIVENESS

- Mobile-first Tailwind classes
- Navbar: hamburger on mobile, full links on desktop
- Hero: stacks to single column on mobile, terminal hidden on smallest screens
- Bento grid: 4-col on desktop, 2-col on tablet, 1-col on mobile
- Projects: full cards on desktop, stacked on mobile
- Experience timeline: collapses to left-aligned on mobile (no right panel)
- All font sizes: use `clamp()` or Tailwind responsive variants

---

## PERFORMANCE & SEO

```typescript
// app/layout.tsx metadata
export const metadata = {
  title: 'Zain Raza Jafri — Cloud & DevOps Engineer',
  description: 'Cloud & DevOps Engineer specialising in AWS infrastructure, Terraform IaC, Docker, and CI/CD pipelines. Based in Lahore, Pakistan.',
  keywords: ['Cloud Engineer', 'DevOps Engineer', 'AWS', 'Terraform', 'Docker', 'CI/CD', 'Lahore'],
  openGraph: {
    title: 'Zain Raza Jafri — Cloud & DevOps Engineer',
    description: 'Cloud & DevOps Engineer — AWS, Terraform, Docker, CI/CD',
    url: 'https://zainjafri4.vercel.app', // user will update to actual domain
    siteName: 'Zain Raza Jafri',
    locale: 'en_US',
    type: 'website',
  },
  twitter: {
    card: 'summary_large_image',
    title: 'Zain Raza Jafri — Cloud & DevOps Engineer',
  },
}
```

Additional:
- `next/image` for all images (automatic optimisation)
- Lazy load below-fold sections
- No unused CSS (Tailwind purge)
- Lighthouse score target: 95+ on all metrics

---

## ENVIRONMENT VARIABLES

Create `.env.example` with only the keys that are actually used. Minimum if using EmailJS:

```
VITE_EMAILJS_SERVICE_ID=
VITE_EMAILJS_TEMPLATE_ID=
VITE_EMAILJS_PUBLIC_KEY=
```

If using Next.js instead of Vite, prefix with `NEXT_PUBLIC_` instead of `VITE_`. Only add `MONGODB_URI` or email credentials if you chose the backend route.

---

## DEPLOYMENT NOTES

**Vercel does not require any changes to your code.** It auto-detects React/Vite and Next.js projects. Do NOT add a `vercel.json` unless there is a specific non-standard config reason — it is not needed. Push the repo to GitHub, connect to Vercel, it deploys. Any framework (React, Next.js, Vite) works on Vercel without code modifications.

Add a `README.md` for the repo with:
1. Local setup instructions (`npm install`, `npm run dev`)
2. EmailJS setup (create account, service, template — add IDs to `.env`)
3. How to update resume PDF (`/public/resume.pdf`)
4. How to update profile photo (`/public/zain.jpg`)
5. Vercel deploy: connect GitHub repo → auto-deploy on push

---

## FINAL REQUIREMENTS CHECKLIST

Before delivering, verify:
- [ ] All personal data matches exactly what is in this prompt — no invented content
- [ ] No placeholder text like "Lorem ipsum" anywhere
- [ ] Terminal animation in hero actually runs (not just static text)
- [ ] Incident Highlight section renders as a dramatic standalone section, not buried as a bullet point
- [ ] Contact form actually submits — EmailJS (or chosen solution) is wired and sends to zainjafri4@gmail.com
- [ ] Dark mode is default, light mode toggle works
- [ ] Fully responsive — test all breakpoints mentally
- [ ] All links are correct: LinkedIn → `https://linkedin.com/in/zainjafri4`, GitHub → `https://github.com/zainjafri4`, Email → `mailto:zainjafri4@gmail.com`
- [ ] `/resume.pdf` and `/zain.jpg` are referenced but the AI should create clear placeholder comments, not broken links
- [ ] `package.json` includes all dependencies with correct versions
- [ ] TypeScript — no `any` types unless genuinely unavoidable
- [ ] `.env.local.example` exists and documents all required variables

---

*This prompt is self-contained. Build the complete website without asking follow-up questions.*
*Every design decision should serve one goal: making this portfolio the strongest representation of a senior Cloud & DevOps Engineer.*
