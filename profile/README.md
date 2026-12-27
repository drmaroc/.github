<p align="center">
  <a href="https://drmaroc.com"><img src="https://raw.githubusercontent.com/drmaroc/.github/main/profile/assets/drmaroc.svg" alt="Dr Maroc" width="96" height="96"></a>
</p>

<h1 align="center">Dr Maroc</h1>

<p align="center">
  Connecting patients and healthcare professionals.<br>
  Find a doctor and book online; run a practice from one place.
</p>

<p align="center">
  <a href="https://drmaroc.com"><b>drmaroc.com</b></a> ·
  <a href="https://ismailzahir.com/en/projects/drmaroc"><b>How it is built</b></a> ·
  <a href="https://drmaroc.github.io/hashtoll/"><b>Open source</b></a> ·
  <a href="mailto:contact@drmaroc.com"><b>Contact</b></a>
</p>

---

Dr Maroc is a healthcare platform for patients, doctors and health centers in Morocco, in French, Arabic and English.

## How it works

```mermaid
flowchart TB
    patient(["Patient"])

    subgraph platform["Dr Maroc"]
        directory["🔎 Directory<br/>doctors and centers"]
        booking["📅 Online booking"]
        reviews["⭐ Reviews"]
        profile["🪪 Public profile<br/>services and fees"]
        calendar["🗓️ Calendar<br/>and waiting room"]
        records["📋 Patient records<br/>and prescriptions"]
        billing["💳 Billing<br/>and payments"]
    end

    practice(["Practice<br/>doctors and assistants"])

    patient -- "searches" --> directory
    patient -- "books" --> booking
    patient -- "rates a visit" --> reviews
    directory --> profile
    reviews --> profile
    booking --> calendar
    booking -. "confirmation, reminder" .-> patient
    calendar --> records
    records --> billing
    profile --- practice
    calendar --- practice
    records --- practice
    billing --- practice

    classDef person fill:#0b7369,stroke:#0b7369,color:#ffffff
    classDef step fill:#ffffff,stroke:#04b0a1,color:#111827
    class patient,practice person
    class directory,booking,reviews,profile,calendar,records,billing step
    style platform fill:#04b0a11a,stroke:#04b0a1
```

## Why Dr Maroc

Many practices still run on a paper appointment book, a phone that rings all day and handwritten prescriptions. Dr Maroc
replaces them with one tool per role, so doctors spend their time on consultations and patients book without calling.

## For patients

- **Find a doctor** or a health center by specialty and city, and see the fees.
- **Book online**, and follow your appointments in one place.
- **Be reminded** before each appointment.
- **Leave a review** after a visit.

## For healthcare professionals

- **Calendar:** working hours, absences, online booking and the waiting room.
- **Patient records:** consultations, prescriptions, medical certificates and forms, from your own templates.
- **Billing:** services, prices, charges and payments.
- **Team:** assistants and members, each with their own access, in a practice or a health center.
- **Visibility:** a public profile where patients find you and book.

## How it is built

- **One portal per role**, for patients, practitioners, managers and administrators, over shared libraries.
- **A modular backend**: one application, split by domain, that checks every permission on the server.
- **Sign-in as its own service**, self-hosted, with two-factor authentication.
- **Everything in Git**: code, pipelines and infrastructure, released the same way every time.

| Layer | Technologies |
| --- | --- |
| Portals and website | Angular, Nx, PrimeNG, Next.js, Tailwind CSS |
| Backend | Java, Spring Boot, PostgreSQL, Redis |
| Identity | Keycloak |
| Delivery and monitoring | Docker, GitHub Actions, Prometheus, Loki, Grafana |

**Read more:** [the architecture and the decisions behind it](https://ismailzahir.com/en/projects/drmaroc), by Ismail ZAHIR, who designed and built the
platform.

## Open source

| Project | What it does |
| --- | --- |
| [**hashtoll**](https://github.com/drmaroc/hashtoll) | A self-hosted proof of work that refuses automated form submissions: no puzzle, no cookie, no third party. For Java, Spring Boot, React and Angular. |

The platform itself is developed internally, in private repositories.

## Contact

- **Partnerships and questions:** [contact@drmaroc.com](mailto:contact@drmaroc.com)
- **Security:** report a vulnerability privately, as our
  [security policy](https://github.com/drmaroc/.github/blob/main/.github/SECURITY.md) describes.
