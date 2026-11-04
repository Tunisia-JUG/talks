---
name: "☕ JUG Speaker Proposal"
about: Submit your talk idea for our next Java User Group meetup!
title: "[Talk]"
labels: "\U0001F4E5 Inbox (Submissions)"
assignees: ''

---

name: "☕ JUG Speaker Proposal"
description: Submit your talk idea for our next Java User Group meetup!
title: "[Talk] "
labels: ["📥 Inbox (Submissions)"]
body:
  - type: markdown
    attributes:
      value: |
        Thank you for proposing a talk! Please fill out the form below to help the organizing team and the community review your proposal.

  - type: input
    id: speaker-name
    attributes:
      label: "👤 Speaker Name"
      placeholder: "e.g., Jane Doe"
    validations:
      required: true

  - type: dropdown
    id: talk-format
    attributes:
      label: "⏱️ Talk Format"
      options:
        - "Main Talk (45-50 mins)"
        - "Lightning Talk (10-15 mins)"
        - "Deep-Dive Workshop (2 hours)"
    validations:
      required: true

  - type: dropdown
    id: talk-category
    attributes:
      label: "💡 Main Topic Category"
      options:
        - "Core Java & JVM"
        - "Frameworks & Libraries (Spring, Quarkus, etc.)"
        - "AI & LLM Integration (LangChain4j, Spring AI)"
        - "Alternative JVM Languages (Kotlin, Scala, etc.)"
        - "Architecture & Practices (DDD, Microservices)"
        - "Cloud & DevOps for Java"
    validations:
      required: true

  - type: dropdown
    id: audience-level
    attributes:
      label: "📊 Target Audience Level"
      options:
        - "Beginner / Junior"
        - "Intermediate"
        - "Advanced / Senior"
    validations:
      required: true

  - type: textarea
    id: talk-abstract
    attributes:
      label: "📝 Talk Abstract / Summary"
      description: "Provide a 3-5 sentence description of your talk. What will the audience learn?"
      placeholder: "In this session, we will explore how to build a RAG architecture using LangChain4j and Spring Boot..."
    validations:
      required: true

  - type: textarea
    id: speaker-bio
    attributes:
      label: "ℹ️ About You"
      description: "A brief bio and your preferred contact method or social links (LinkedIn, X/Twitter, GitHub, Mastodon)."
      placeholder: "Software Engineer at TechCorp. Creator of cool-lib. Catch me on LinkedIn: ..."
    validations:
      required: true
