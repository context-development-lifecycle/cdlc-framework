# Organizational context

> **Proposal v0.1.0.** This document starts as sections 2, 2.1 and 2.3 of the [manifesto](../MANIFESTO.md), word for word. It is where this part of the framework will be developed in detail. Changes go through a pull request; see [CONTRIBUTING.md](../CONTRIBUTING.md).

## 2. Organizational context and intent

Every enterprise operates with an extensive body of context that informs what it builds, how it operates and how it evolves.

This context includes business objectives, products, services, business capabilities, operating processes, organizational structures, information, data, applications, technology platforms, policies, standards, architectural decisions, constraints and obligations.

It originates from different stakeholder groups and is expressed through different disciplines and systems.

A useful starting point for understanding this context is to distinguish the architectural subjects it concerns.

## 2.1 The domains of organizational context

This proposal adopts four primary architectural domains as an initial classification, drawing on established Enterprise Architecture practice.

**Business domain**

Describes what the organization does, why it does it and how it delivers value.

It includes:

- Business strategy and objectives.
- Business capabilities and value streams.
- Business functions and processes.
- Products and business services.
- Stakeholders, customers and partners.
- Organizational structures, people, roles and responsibilities.
- Business policies and operating models.

**Data and information domain**

Describes the information an organization manages, creates, exchanges and depends upon.

It includes:

- Business information concepts.
- Data entities and relationships.
- Data assets and information models.
- Data ownership and stewardship.
- Information flows and exchanges.
- Data classification, quality and retention requirements.

**Application domain**

Describes the software applications and application capabilities that support business operations and manage information.

It includes:

- Software products and systems.
- Applications and application components.
- Application services.
- APIs and interfaces.
- Application interactions and integrations.
- Application dependencies and behaviour.

**Technology domain**

Describes the technology foundations that support applications, information and business operations.

It includes:

- Technology components and platforms.
- Infrastructure and hosting environments.
- Networks and connectivity.
- Runtime environments.
- Deployment architecture.
- Technology services and standards.

These domains are interdependent, not isolated classifications.

![The four domains of organizational context, with cross-cutting concerns](../diagrams/context-domains.svg)

For example, a payment business service may depend on several business processes, application services, application components, data entities, technology services and security controls.

A change to one architectural subject can therefore have implications across several others.

Security, access control, risk, compliance, resilience and other governance concerns cut across these domains. They should not be treated as isolated concerns belonging exclusively to one domain.

This classification is a starting proposal for CDLC. Its completeness, boundaries and relationship to existing Enterprise Architecture taxonomies are open for industry discussion.

## 2.3 The fragmentation problem

Organizational context exists across enterprise architecture repositories, requirements management systems, IT service management platforms, application and code repositories, data catalogues, identity systems, policy repositories, documents, spreadsheets, email, collaboration platforms and individual expertise.

The same subject may be described differently across these sources. Decisions may conflict. Documents may be outdated. Ownership may be unclear. An approved exception may exist only in a meeting record. A policy may have changed without its architectural implications being reflected elsewhere.

Experienced people often compensate for these gaps through institutional knowledge, relationships and judgment.

Agent-enabled systems cannot safely assume that this implicit understanding exists.

The problem is not simply information accessibility. It is the absence of consistently governed relationships between information, organizational authority, approved intent and realized systems.
