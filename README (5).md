# Web Development Portfolio

A curated collection of websites developed by **Sohaib Chaudhry**, featuring client business websites, professional personal branding, and e-commerce storefront development.

## Featured Projects

| Project | Category | Live Website |
| --- | --- | --- |
| Sweetpea Space Cleaning | UK client · Service business | [Visit website](https://www.sweetpeaspace.uk/) |
| Kargage 2 Travel | Client website | [Visit website](https://kargage2travelntot.vercel.app/) |
| Lutalo K. Aryee | Client · Personal portfolio | [Visit website](https://luwilldo.vercel.app/) |
| Felt & Form | E-commerce storefront | [Visit website](https://feltandform.vercel.app/) |

---

## 01 · Sweetpea Space Cleaning

**Featured client project · Leeds, United Kingdom · AI-integrated business website**

A service-focused website for a UK cleaning company offering residential, commercial and specialist cleaning. The website presents the company's services, provides an integrated AI chatbot for customer inquiries, and connects quote request forms to an automated outbound voice agent for lead qualification and appointment booking.

### Project highlights

- Dedicated cleaning service sections and company information.
- Customer review and frequently asked question sections.
- Quote request form collecting customer contact information and service requirements.
- Direct contact and booking calls to action.
- Integrated AI chatbot for website visitors and customer inquiries.
- Automated outbound voice follow-up triggered by website form submissions.

### AI Integrations

- **AI Chatbot:** Conversational AI integrated into the website to assist visitors with customer inquiries.
- **Outbound AI Voice Agent:** Calls leads after they submit the website inquiry form, explains services, collects missing details, provides quotes, and books appointments when the customer agrees.
- **n8n Workflow Automation:** Connects website form submissions to Retell AI, passing lead information into the outbound call.
- **Cal.com Integration:** Enables the voice agent to check calendar availability and schedule appointments.

### AI Integration Architecture

```mermaid
flowchart TD
    A[Website visitor] --> W[Sweetpea Space website]
    W --> X[AI chatbot]
    X --> Y[Customer assistance]
    W --> B[Quote request form]
    B --> C[n8n automation]
    C --> D[Retell AI outbound agent]
    D --> E[Qualify lead and explain service]
    E --> F[Provide quote]
    F --> G{Customer wants to book?}
    G -->|Yes| H[Check calendar availability]
    H --> I[Book appointment via Cal.com]
    G -->|No| J[Close or arrange follow-up]
```
### Project Links

[![Live Website](https://img.shields.io/badge/Live-Website-2ea44f?style=for-the-badge&logo=googlechrome&logoColor=white)](https://www.sweetpeaspace.uk/)

[![Source Code](https://img.shields.io/badge/Source-Code-181717?style=for-the-badge&logo=github)](https://github.com/SOHAIBCHAWDRY/sweetpeaspace)


---

## 02 · Kargage 2 Travel

**Client project · Website development**

A website developed for a client as part of my web development work. The deployed project is available through the Vercel link below.

### Project highlights

- Client-focused website development.
- Public deployment hosted on Vercel.

[![Visit Website](https://img.shields.io/badge/Live_Website-Kargage_2_Travel-2563EB?style=for-the-badge)](https://kargage2travelntot.vercel.app/)

---

## 03 · Lutalo K. Aryee — Personal Portfolio

**Client project · Personal branding & professional services**

A professional portfolio website for Lutalo K. Aryee, a social media strategist and founder of A Simple Business Solutions. The website presents his professional background, consulting services, expertise and contact opportunities.

### Project highlights

- Personal branding and professional biography.
- Sections for social media consulting, management, training, coaching and speaking engagements.
- Client review section and service-focused calls to action.
- External calendar booking links for consultation calls.
- External checkout link for a digital guide.
- Deployment on Vercel.

[![Visit Website](https://img.shields.io/badge/Live_Website-Lutalo_K_Aryee-2563EB?style=for-the-badge)](https://luwilldo.vercel.app/)

---

## 04 · Felt & Form

**E-commerce project · Online storefront**

An online store developed under the Felt & Form brand, focused on showcasing goods through a dedicated shopping website.

### Project highlights

- E-commerce storefront development.
- Brand-focused web presentation.
- Deployment on Vercel.

[![Visit Store](https://img.shields.io/badge/Live_Store-Felt_and_Form-8B5E3C?style=for-the-badge)](https://feltandform.vercel.app/)

---

## Skills Demonstrated

- Web development and client-oriented delivery
- Business websites and service presentation
- Personal portfolio and professional branding websites
- E-commerce storefront development
- Lead capture and external service integrations
- Website deployment
- Conversational AI chatbot integration
- Outbound Voice AI and lead automation
- AI-powered business workflow integration

## About This Repository

This repository serves as a central showcase of selected web development projects. Each project includes a live website link for direct review; separate video demonstrations are not required. Individual project repositories may be linked separately where source code is available and authorized for public sharing. Client-owned code, credentials, private configurations and customer information are not included.

## Author

**Sohaib Chaudhry** — AI Automation Engineer & Web Developer  
Former Founder of NexVoice AI

[LinkedIn](https://www.linkedin.com/in/sohaibchaudhary/)
