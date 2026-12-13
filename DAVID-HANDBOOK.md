# David — Living Handbook

**Version:** 0.2  
**Status:** Working document  
**Last updated:** 13 December 2026

## Contents

- [What is David?](#what-is-david)
- [The inspiration behind the name](#the-inspiration-behind-the-name)
- [Purpose](#purpose)
- [Our identity](#our-identity)
- [Philosophical foundation](#philosophical-foundation)
- [Value proposition](#value-proposition)
- [Communication channels](#communication-channels)
- [The distribution model](#the-distribution-model)
- [Customer Journey and Relationship Management](#customer-journey-and-relationship-management)
- [How we work](#how-we-work)
- [Guiding principles](#guiding-principles)
- [Current development areas](#current-development-areas)
- [Decisions and learning log](#decisions-and-learning-log)

---

## What is David?

David is an online sankirtan initiative that creates opportunities for people to encounter Krishna consciousness through transcendental literature, digital media, meaningful conversations and other forms of engagement.

It extends the spirit of book distribution into the online environment.

David is both a book-distribution initiative and an evolving system through which people can participate in sharing transcendental knowledge.

## The inspiration behind the name

The name David comes from the story of the sculptor who, when asked how he created the statue of David, explained that he removed everything that wasn't David.

This provides a guiding principle for the project:

**Discover what David is by removing what doesn't belong.**

We should continually ask:

*Is this David?*

We aim to remove unnecessary complexity, distractions, inappropriate marketing and anything that doesn't serve the purpose.

## Purpose

To make the wisdom of Krishna consciousness accessible to people, helping them explore their true nature, their relationship with Krishna and the possibility of a life centred on loving service.

The distribution of transcendental literature is a central expression of this purpose.

The initiative is aligned with the seven purposes of ISKCON.

## Our identity

**The Possibility of Being: Great, Happy, Joyful, Generous, Creative.**

These are qualities we seek to embody in how we work, communicate, create and serve.

They are not simply qualities we hope to achieve in the future. They are how we approach the work now.

David is intended to be a collective identity that people can serve, contribute to and represent.

It should not depend on one individual's personality or abilities.

## Philosophical foundation

### Acintya-bhedābheda-tattva

Online sankirtan and street sankirtan are simultaneously one and different.

The medium changes, but the underlying devotional purpose remains.

Street book distribution involves personal encounters, conversations and the distribution of transcendental literature.

Online distribution can create similar opportunities through videos, websites, digital conversations and online book requests.

David should not merely imitate street distribution mechanically. It should express the same spirit through a different medium.

### The iron in the fire

When iron is placed in fire, it takes on the qualities of fire.

Similarly, association with Krishna and Krishna consciousness offers an opportunity for transformation.

Our digital touchpoints should therefore be more than mechanisms for attracting attention. They should provide genuine opportunities to encounter and engage with Krishna-conscious knowledge.

### Sankirtan beyond working hours

An online system can continue creating opportunities for distribution even when its contributors are asleep.

Videos can be discovered at any time. Websites can receive requests around the clock. Automated processes can record orders and notify the team.

The physical books still need to be fulfilled and delivered, but the discovery and ordering process need not depend on someone being present.

## Value proposition

A developing proposition:

An opportunity to encounter Krishna consciousness through transcendental knowledge, meaningful conversations and literature, and to embark on a journey of self-discovery.

There are two complementary groups to consider:

### Readers and seekers

Opportunities to explore questions about life, consciousness, identity, happiness, spirituality and our relationship with Krishna.

### Devotees and contributors

Opportunities to participate in sankirtan, distribute transcendental knowledge and contribute their abilities in service.

The value proposition needs further exploration and validation with people.

## Communication channels

All communication channels should express the same underlying purpose, value proposition and identity.

Potential channels include:

- **YouTube:** introduce ideas, answer questions and inspire discovery.
- **Website:** help people explore and obtain relevant literature.
- **Conversations:** understand people's interests and share knowledge.
- **Email:** continue relationships with people who welcome further contact.
- **Communities:** create opportunities for discussion and participation.
- **Physical book distribution:** maintain the personal spirit of sankirtan.

Each channel is a touchpoint and an opportunity for meaningful association.

## The distribution model

David should support three forms of discovery:

1. **Active demand:** people already searching for particular books or subjects.
2. **Latent interest:** people with existing interests who may not yet know which books or teachings could help them explore further.
3. **Discovery:** people encountering an idea or book they had never previously considered.

We should offer genuine value without manufacturing demand or pressuring people.

A book is an opportunity for deeper exploration, not simply a product to sell.

## Customer Journey and Relationship Management

Customer Relationship Management (CRM) is the approach and system we use to understand, maintain and develop relationships with people who encounter David.

For David, people may be readers, seekers, recipients of sponsored books, sponsors, distributors or contributors. We should recognise these different relationships rather than treating everyone simply as a customer.

### The customer journey

A possible journey might be:

1. **Discovery:** someone encounters a postcard, YouTube video, recommendation or conversation.
2. **Engagement:** they visit the website, watch a video or explore a subject.
3. **Identification:** they voluntarily provide contact details when requesting a book or another service.
4. **Relationship:** David can recognise them on a subsequent visit and understand relevant previous interactions.
5. **Participation:** they might request more books, sponsor distribution, share content or become a contributor.

Not everyone will follow this journey. Someone can benefit from a video or website without providing personal information or requesting a book.

### First-time visitors

A first-time visitor should be able to explore David without being required to register.

They may:

- Watch a video.
- Read information about a subject.
- Explore recommended books.
- Request a book.
- Choose to receive future updates.

We should make the experience welcoming and straightforward.

### Postcard and QR-code campaigns

One proposed discovery experiment is a postcard distributed in supermarkets or other suitable locations.

Example question:

**How long have you been in the market for yoga and meditation?**

The postcard could invite people to scan a QR code to discover more.

The QR code should lead to a relevant landing page rather than simply the general homepage.

Different postcards or campaigns could use different tracked links so we can understand which locations and messages generate interest.

A memorable web address could also be provided for people who prefer not to scan a QR code.

This is an experiment to validate, not yet an established distribution channel.

### Returning visitors

David should make it easy for returning visitors to continue their journey.

A returning visitor might:

- Explore further subjects.
- Discover additional relevant books.
- Request another book.
- Check an existing request.
- Choose to participate in sponsorship or distribution.

We should avoid repeatedly asking people to enter information we already have.

Initially, email-based recognition using a secure link or verification code could provide access to previous requests without requiring a password-based account.

Browser recognition may also be considered, subject to appropriate privacy and consent requirements.

### Contact identification and email verification

When someone requests a book, David may collect their name and email address.

Email verification can help confirm that the address is valid and belongs to the person making the request.

A possible process:

1. The visitor submits a book request and email address.
2. David sends a verification email.
3. The visitor follows a secure verification link or enters a code.
4. The email address is marked as verified.
5. The verified contact can be associated with their book requests and subsequent interactions.

Email verification and permission to receive marketing communications are separate.

People should be able to request a book without being forced to subscribe to ongoing communications.

### Customer Relationship Management system

Initially, David can use Google Sheets and Google Apps Script as a simple CRM system.

The information could be organised into three related records.

**Contacts**

- Contact ID
- Name
- Email address
- Email verification status
- Marketing permission and date
- First interaction date
- Most recent interaction date

**Orders**

- Order reference
- Contact ID
- Book or product
- Contribution
- Payment status
- Fulfilment status
- Order date

**Interactions**

- Interaction ID
- Contact ID, where known
- Date
- Source (YouTube, postcard, referral, etc.)
- Campaign
- Subject or video
- Interaction type

This structure allows one person to have multiple interactions and book requests without creating a separate contact record each time.

The CRM should help us understand how people discover David, what they explore and how they choose to participate.

### Privacy and communication preferences

We should collect only information that has a clear purpose.

People should understand:

- What information is collected.
- Why it is collected.
- How it will be used.
- How long it will be retained.
- How they can exercise their privacy rights.

Email verification does not constitute consent to receive marketing communications.

Ongoing communications should be voluntary, with a clear and accessible way to unsubscribe.

Access to contact and order information should be limited to people who need it to perform their responsibilities.

## How we work

We aim to build David as a team and a repeatable system.

Our approach combines:

- Devotional purpose and service.
- Listening to people's interests and questions.
- Small experiments and learning from real behaviour.
- Simple, reliable technology.
- Clear operating procedures.
- Opportunities for others to contribute their abilities.

We should build something that others can understand, use and eventually adapt without requiring professional development skills or a large budget.

## Guiding principles

- Keep the purpose central.
- Create genuine value for the person receiving our communication.
- Be welcoming, generous and non-pressuring.
- Let the quality of the service reflect our identity.
- Prefer simplicity over unnecessary complexity.
- Learn from real people and real experiences.
- Make the system reliable and repeatable.
- Enable others to participate.
- Respect people's privacy and choices.
- Continually ask: **Is this David?**

## Current development areas

These are areas for ongoing work, not completed decisions.

- Clarify the purpose, identity and value proposition.
- Develop the Business Model Canvas.
- Explore the Value Proposition Canvas for readers, sponsors and contributors.
- Identify and test communication channels.
- Develop the YouTube content approach.
- Test postcard and QR-code discovery experiments.
- Validate people's interests and needs.
- Design first-time and returning visitor journeys.
- Establish email verification and contact management.
- Develop a simple book-distribution journey.
- Document book fulfilment and payment procedures.
- Develop a system that can be replicated by other distributors and groups.

## Decisions and learning log

Record significant decisions, experiments, observations and changes here.

| Date | Subject | Decision or learning |
|---|---|---|
| 13 Dec 2026 | Project identity | Great, Happy, Joyful, Generous and Creative are guiding qualities. |
| 13 Dec 2026 | Online sankirtan | Digital distribution is an extension of the spirit of street sankirtan. |
| 13 Dec 2026 | Technology | Systems can create opportunities for distribution around the clock. |
| 13 Dec 2026 | CRM | Begin with Google Sheets and Apps Script; design around contacts, orders and interactions. |
| 13 Dec 2026 | Visitor experience | Exploration should be possible without mandatory registration. |

---

*This is a living document. It should evolve as we learn, test ideas and discover what David is.*
