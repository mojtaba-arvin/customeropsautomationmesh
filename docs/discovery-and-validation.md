# Discovery and validation

## Purpose

This document records questions and proposed validation expectations that remain open for the CustomerOpsAutomationMesh product concept. It is not an approved execution plan, voice-agent specification, contact-center standard, architecture, privacy assessment, or release gate.

## Product identity and primary workflow

- Is the primary product a voice agent, an assistant for sales/order follow-up, or a broader customer-operations layer?
- Who is the primary buyer and day-to-day user?
- Which customer interaction and follow-up workflow is most valuable to validate first?
- Which interactions require direct human handling, supervised automation, or bounded automation?
- Which existing systems remain the authoritative source for customer, order, visit, and complaint state?

## Persian-language interaction

- Which Persian varieties, registers, and speaking styles must be supported?
- How should dialect, background noise, interruptions, code-switching, names, addresses, and product terminology be handled?
- Which channels are in scope: voice, calls, messaging, or other customer conversations?
- What quality level is required before a system may respond without a person?
- How should uncertainty, misunderstanding, and customer correction be handled?

## Sales and order follow-up

- Which sales inquiries and follow-up workflows are relevant?
- What is the approved source for product, price, availability, and delivery information?
- Which order statuses and events may be communicated?
- Which actions require confirmation or handoff to an authorized employee?
- How are promises, follow-up dates, and unresolved requests recorded?

## Visit coordination

- What kinds of customer or field visits are in scope?
- Which system owns availability, scheduling, and confirmed appointment state?
- Who may book, move, or cancel a visit?
- What location, access, and timing details are required?
- What happens when requested times are unavailable or the request is unclear?

## Complaint handling and escalation

- Which complaint types and categories are relevant?
- Which complaints require immediate human handling?
- What evidence and context should accompany a complaint handoff?
- Who owns severity, resolution, refunds, compensation, and customer commitments?
- How are disagreements, repeat complaints, and unresolved cases handled?

## Conversation context and prioritization

- How are customer interactions linked across channels without merging different people or accounts?
- Which customer and operational records may be used for prioritization?
- What signals identify urgency or repeated customer effort?
- How are source freshness, confidence, and missing records represented?
- How can a customer or employee correct inaccurate interaction context?

## Human oversight and operating authority

- Which workflow steps may be automated, assisted, or performed only by authorized employees?
- What information must be confirmed before a customer-facing commitment is made?
- How does a human take over an interaction or correct an action?
- Which events must be logged for review and accountability?
- How are failed handoffs, unavailable systems, and interruptions recovered?

## Privacy, consent, and governance

- What recording and transcription notices, consent, or other lawful bases apply?
- Which personal, financial, order, location, or complaint data may be present?
- What redaction, purpose limitation, retention, deletion, and access controls are required?
- Which roles may access transcripts, summaries, and operational records?
- Which jurisdictional and contractual requirements govern customer communications?

## Proposed validation expectations

The product research suggested the following categories as possible checks. They are retained as proposed validation expectations, not approved requirements or evidence of existing implementation.

1. Customer-facing responses should be grounded in authorized, current operational information.
2. Persian-language interactions should expose uncertainty and provide a safe handoff when understanding is insufficient.
3. Sales/order follow-up should preserve commitments and distinguish verified status from estimates or assumptions.
4. Visit coordination should not communicate an appointment as confirmed until the authoritative scheduling process confirms it.
5. Complaints and consequential or sensitive requests should preserve context and route to an authorized human owner.
6. Customer and operational context should be traceable to sources and correctable when inaccurate.
7. Recording, transcript, and customer data should respect authorization, consent, privacy, access, retention, and audit requirements.

## Evidence required before claims are made

Do not claim Persian conversation accuracy, autonomous call resolution, correct order handling, successful visit booking, complaint resolution, reduced service cost, customer satisfaction improvement, privacy compliance, or production readiness without evidence appropriate to the exact workflow, language, channel, and operating conditions.

Useful evidence may eventually include authorized de-identified sample interactions, Persian speech and text scenarios, sales and order follow-up cases, visit coordination examples, complaint and escalation scenarios, interrupted or unclear conversations, system-unavailable failures, human handoff review, and feedback from service teams and customers. The exact evidence set, sample scope, and pass criteria have not been selected.

## Decisions intentionally left open

No architecture or implementation decision is established by this document. It does not choose telephony or messaging providers, speech recognition, text-to-speech, language models, agent frameworks, customer identity resolution, CRM/order/calendar integrations, interaction schemas, escalation routing, deployment platform, local infrastructure requirements, delivery form, or release process.

Those decisions should follow validated customer workflows, human-oversight needs, data rights, privacy requirements, and measurable evidence criteria rather than being inferred from this discovery note.
