# OpenAPI Initiative: SIG Liaison & Ambassador Guide

*A practical guide for Industry Standards SIG members introducing API and workflow standardization to industry groups.*

## Executive Summary

Industry groups create standards so their members can work together instead of reinventing the same things in incompatible ways. As industries increasingly rely on APIs to exchange information and deliver services, the need for a common approach to describing those APIs becomes equally important.

The OpenAPI Initiative (OAI) develops open specifications that help industries describe what their APIs do, how they work together, and how those descriptions can be adapted for different needs.

By adopting these specifications, industry groups can establish a common foundation for interoperability, reduce the cost of integration for their members, and make it easier for new participants to enter their ecosystems.

This guide helps SIG liaisons introduce the OpenAPI Initiative and its specifications to leadership, standards committees, and partner organizations. It addresses three questions.

- What do the OpenAPI Initiative and its specifications do?
- How does adoption benefit an industry group and its members?
- What does adoption involve, and how can industry groups get started?

## What is the OpenAPI Initiative?

The OpenAPI Initiative (OAI) is a self-governing open-source project under the Linux Foundation umbrella. It is community-led and vendor-neutral, with no single company controlling its direction.

The OAI brings several complementary specifications together.

| Specification | What it enables |
| --- | --- |
| **OpenAPI Specification (OAS)** | A common way to describe what an HTTP API does. |
| **Arazzo Specification** | A common way to describe how API operations work together to achieve an outcome. |
| **Overlay Specification** | A common way to customize or update an API description without modifying the original document. |

Each specification addresses a distinct need. Industry groups can adopt them according to their priorities.

## What is the OpenAPI Specification?

The OpenAPI Specification (OAS) gives organizations a standard way to describe an HTTP API, including the operations it offers, the information it expects, and the responses it returns. Both people and machines can read the description without access to the source code.

Because OAS is widely adopted, a large ecosystem of tools and vendors already supports it, from documentation generators and testing tools to code generation platforms and API gateways.

### The problem OAS solves

In most organizations, APIs already exist. Inconsistent descriptions can make them difficult to discover, understand, and use. The knowledge of how an API works may live in a few people's heads, scattered documentation, or implementation guides maintained independently by different organizations.

| Without a common API description standard | With OAS |
| --- | --- |
| Partners independently interpret API documentation | Partners work from a common API contract |
| Teams reinvent capabilities they cannot find | Existing capabilities are easier to discover and reuse |
| Documentation varies across providers | API descriptions follow a consistent structure |
| Organizations develop custom tooling | Members can use a shared tooling ecosystem |
| Compliance teams rely on manual explanations | Teams can inspect machine-readable API descriptions |

### Why should an industry group adopt OAS?

When a standards body publishes its API standards using OAS, every participating organization can build against the same description, regardless of the technologies, vendors, or implementation approaches it chooses.

This reduces ambiguity, supports consistent implementation, and allows members to invest more of their resources in the services they provide.

**But describing each API consistently addresses only part of the interoperability challenge.**

Consider an industry group that has standardized APIs for identity verification, loan applications, and payments. Every participating institution understands what each API does, what information it requires, and what it returns.

Several questions remain.

- When should identity verification take place?
- What information from the verification process should accompany a loan application?
- What happens if verification requires additional review?
- Under what conditions can a payment be initiated?

These questions concern how APIs work together to deliver a business outcome. As industry groups standardize increasingly complex services, they also need a common way to describe the relationships between those APIs. This is where the Arazzo Specification comes in.

## What is the Arazzo Specification?

The Arazzo Specification is an open standard for describing workflows across one or more APIs in a format that both people and machines can read.

An Arazzo workflow can describe how individual API operations come together to accomplish a task, including the following details.

- Which operations need to occur and in what order.
- What information passes from one operation to another.
- What constitutes a successful outcome at each step.
- When a process should continue, wait, retry, or stop.
- How common workflows can be reused across different business processes.

For example, an identity verification API may successfully receive a request while the customer's identity remains unverified. A workflow can describe how to proceed when verification is approved, declined, or pending further review.

This distinction between a successful API response and a successful business outcome is particularly important when multiple organizations participate in delivering a service.

### How OAS and Arazzo work together

| OpenAPI Specification | Arazzo Specification |
| --- | --- |
| What can this API do? | How do we accomplish a task using these APIs? |
| What information does an operation require? | How does information move between operations? |
| What responses can an operation return? | Which outcomes allow the workflow to continue? |
| What capabilities are available? | How can those capabilities be combined and reused? |

OAS and Arazzo are separate, complementary specifications. Industry groups can build on their existing investment in OAS by introducing Arazzo wherever a shared understanding of workflows would benefit their members.

### The problem Arazzo solves

Guidance on how to combine APIs often lives in implementation manuals, process diagrams, and supplementary documentation. Each member must interpret that guidance independently. Differences in interpretation can create integration challenges even when every participant conforms to the same API specifications.

Arazzo gives standards bodies a way to publish reference workflows alongside their API standards, making the intended use of those APIs explicit, reusable, and machine-readable.

### Why should an industry group adopt Arazzo?

| Industry challenge | How Arazzo helps |
| --- | --- |
| Members interpret implementation guidance differently | Publish a shared description of the intended workflow |
| Business processes span multiple APIs and organizations | Describe end-to-end use cases across participating systems |
| Common processes appear in multiple standards | Define reusable workflows that other workflows can reference |
| Members handle exceptions inconsistently | Describe expected behavior when operations succeed or fail |
| Business processes require delayed responses | Describe how systems coordinate and respond to asynchronous events |
| Conformance is difficult to assess across an entire process | Provide a foundation for automated workflow testing and validation |

### What this looks like in practice

The following examples illustrate potential applications of Arazzo across industries.

**Financial services — Loan origination**

A financial services standards body publishes APIs for identity verification, loan applications, and payments. It can use Arazzo to describe how these capabilities work together throughout the lending process, including what happens when an application requires additional review or is declined.

**Telecommunications — Service provisioning**

A telecommunications standards body publishes APIs that allow network operators to offer capabilities to industry partners. It can use Arazzo to describe how a partner checks service eligibility, requests activation, and receives confirmation, including scenarios where activation is delayed or unsuccessful.

**Supply chain — Order fulfillment**

A supply chain standards body can describe how buyers, suppliers, and logistics providers exchange information throughout the fulfillment process, from purchase order submission and inventory confirmation to shipment and delivery.

## What adoption means for industry groups and their members

The value of adopting a common specification grows as more participants in an ecosystem use it. A standards body's investment in shared API descriptions and workflows can benefit every organization implementing those standards.

### For industry standards bodies

- Establish a consistent approach to publishing and maintaining API standards.
- Reduce ambiguity in how members interpret implementation guidance.
- Publish reusable reference workflows for common industry processes.
- Support more consistent testing and conformance assessment.
- Draw on an established, vendor-neutral ecosystem of tools and expertise.

### For member organizations

- Reduce the effort required to understand and implement industry standards.
- Make existing capabilities easier to discover and reuse.
- Identify integration issues earlier in the development process.
- Onboard new partners using shared implementation references.
- Retain flexibility in the choice of technology and vendors.

### What adoption actually involves

Industry groups can introduce these specifications incrementally, based on their existing standards, technical maturity, and member needs.

| Their concern | What adoption actually means |
| --- | --- |
| Do we need to rebuild our APIs? | Existing APIs can remain in place. OAS describes the capabilities they already provide. |
| Do we need to replace our existing standards? | OAI specifications can complement existing industry standards and implementation guidance. |
| Do we need to adopt every specification? | Each specification can be adopted independently according to the group's needs. |
| Do we need to use a particular vendor? | The specifications are open and vendor-neutral. |
| What if our members already use different technologies? | Members can maintain their own implementations while working from shared descriptions. |
| Do we need to standardize every workflow at once? | A group can begin with a single high-value use case and expand as it learns. |
| Will we lose control over our industry standards? | Industry groups retain ownership of their domain-specific standards, business rules, and governance. |

## The non-technical case for adoption

For industry leaders, the case for adoption rests on a straightforward question. How much time and money do members spend independently solving the same integration problems?

Every time a new participant has to interpret an API, reconstruct a business process, or negotiate how two systems should work together, the industry absorbs a cost. Common specifications allow industry groups to address some of those challenges collectively.

OAS helps establish a shared understanding of the capabilities available across an industry. Arazzo helps establish a shared understanding of how those capabilities come together to deliver services.

The broader opportunity is to make participation in an industry ecosystem easier, reduce the cost of collaboration, and give members more room to innovate.

### Where to start

1. **Identify a shared challenge.** Select a business process that members frequently struggle to implement consistently.
2. **Describe the APIs involved.** Publish or align existing API descriptions using OAS.
3. **Describe the workflow.** Use Arazzo to capture the sequence, dependencies, and expected outcomes where appropriate.
4. **Validate with members.** Invite participating organizations to review the descriptions and test them against their implementations.
5. **Expand incrementally.** Apply what the group learns to additional APIs and workflows.

## Your role as SIG Liaison

As a liaison, your role is to help industry groups understand how the OpenAPI Initiative's specifications can support their existing objectives.

You do not need to be an expert in every technical detail. Your contribution is to understand the group's priorities, recognize opportunities for collaboration, and connect the right people.

- Introduce the OpenAPI Initiative to the standards group's leadership and champion mutual coordination.
- Translate the value of OAI specifications into the industry's language and business priorities.
- Identify opportunities to improve how the group describes its APIs and end-to-end workflows.
- Connect the group's technical leads with the relevant OAI specification communities.
- Share resources, case studies, implementation examples, and lessons from similar industries.
- Bring the group's needs and feedback back to the Industry Standards SIG.

## Conversation starters

### Understanding the industry's priorities

- What are the biggest challenges your members face when implementing your standards?
- Where do new participants encounter the most friction when joining your ecosystem?
- Which integration challenges do your members repeatedly solve independently?

### Understanding how APIs are described

- How does your group currently publish and maintain its API standards?
- Do members describe their APIs using a common format?
- How do you assess whether an implementation conforms to your API standards?

### Understanding how APIs work together

- Which business processes require members to use multiple APIs together?
- How do you currently document those end-to-end processes?
- Where do members interpret the same workflow differently?
- Are there common processes that appear across several industry use cases?
- How do you determine whether a member has successfully implemented an entire business process?

### Exploring opportunities for collaboration

- Is there a particular use case where a shared API or workflow description would benefit your members?
- Would your group be interested in developing a reference example with the OpenAPI community?
- What support would help your group evaluate these specifications?

## Resources

### Learn about the specifications

- [OpenAPI Initiative](https://www.openapis.org/)
- [The OpenAPI Specification Explained](https://learn.openapis.org/oas/)
- [The Arazzo Specification Explained](https://learn.openapis.org/arazzo/)
- [Official specification publications](https://spec.openapis.org/)

### Explore the specifications and their communities

- [OpenAPI Specification](https://github.com/OAI/OpenAPI-Specification)
- [Arazzo Specification](https://github.com/OAI/Arazzo-Specification)
- [Overlay Specification](https://github.com/OAI/Overlay-Specification)
- [Industry Standards SIG](https://github.com/OAI/sig-industry-standards)
- [OpenAPI Community](https://github.com/OAI/community)

### Explore Arazzo in greater depth

- [Defining Success](https://learn.openapis.org/arazzo/success-criteria.html)
- [Controlling Workflow Flow](https://learn.openapis.org/arazzo/actions.html)
- [Composing Workflows](https://learn.openapis.org/arazzo/composing.html)
- [Coordinating Asynchronous Steps](https://learn.openapis.org/arazzo/async.html)

---

*Prepared for the OpenAPI Initiative (OAI) Industry Standards SIG*

**Author:** Pooja Vijay Kumar  
**Contributor:** Sandeep Chakravartty

**Acknowledgments**

The Arazzo sections are adapted for industry standards bodies from [The Arazzo Specification Explained](https://learn.openapis.org/arazzo/) by Chris Wood ([PR #225](https://github.com/OAI/learn.openapis.org/pull/225), © OpenAPI Initiative, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).
