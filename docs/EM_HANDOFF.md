# ServiceStart EM handoff

_Fall 2026 → Spring 2027_

Start with the [README](../README.md#getting-started) to run ServiceStart locally and the [architecture guide](ARCHITECTURE.md) to see how the shared app is put together. The [Visionaries development guide](VISIONARIES_DEVELOPMENT.md) has accounts for walking through the camp application as an applicant, an attendee, and an admin. [VolunteerStart and ApplicationStart](DEVELOPMENT_TENANTS.md) are seeded tenants for checking how the same features behave with different organization settings.

## What shipped in Fall 2026

- **Forms.** Admins can build, publish, close, and reopen forms, review responses, and export them to CSV. Members filling out forms that require login can save their progress and come back. Question groups cover repeating entries like emergency contacts and medications. See [how forms are stored](ARCHITECTURE.md#how-forms-are-stored), the [Sprint 4 merge](https://github.com/GTBitsOfGood/servicestart/pull/340), [drafts](https://github.com/GTBitsOfGood/servicestart/issues/338), and [question groups](https://github.com/GTBitsOfGood/servicestart/issues/339).
- **Applicant and attendee portals.** Visionaries drove the application workflow. Accepting an application can move a member from Applicant to Current Attendee, who then sees a different dashboard and their required forms. Member types are defined by each organization, so another nonprofit can set up its own audiences and forms. [Applicant portal](https://github.com/GTBitsOfGood/servicestart/issues/318), [attendee portal](https://github.com/GTBitsOfGood/servicestart/issues/319), [organization-defined member types](https://github.com/GTBitsOfGood/servicestart/issues/336)
- **Event management.** Admins can draft, publish, and edit events. Shift RSVP rules are enforced in the API, including capacity and organization access. [Event lifecycle](https://github.com/GTBitsOfGood/servicestart/issues/277), [shift RSVP rules](https://github.com/GTBitsOfGood/servicestart/issues/278)

## Make the next deployment easier to customize

ServiceStart already gives organizations their own branding, feature toggles, member types, and dashboard layouts. Try onboarding another nonprofit with the current tools and write down each step that needs a code or database change. Where the same setup choices come up across nonprofits, consider exposing them in organization settings or offering a starting layout that each organization can edit. One concrete gap is letting an organization choose which fields are available in its member directory. [#345](https://github.com/GTBitsOfGood/servicestart/issues/345)

If staffing allows, consider putting two teams on ServiceStart in Spring 2027, each working with a different nonprofit on the same codebase. Have the EMs share a backlog for platform changes and review those changes together. Before calling a shared feature done, try it on both tenants with their own settings. That gives us two real workflows to test the customization against.

## Where to pick up

- **Forms.** Decide how revisions to closed forms should affect existing responses, drafts, and CSV exports before enabling question edits. The ticket lays out form versions and in-place edits as options. [#347](https://github.com/GTBitsOfGood/servicestart/issues/347)
- **Volunteering.** Build the admin shift management and volunteer signup/schedule screens on the existing shift API. The follow-up tickets cover attendance and volunteer hours. [Admin shifts](https://github.com/GTBitsOfGood/servicestart/issues/279), [volunteer signup](https://github.com/GTBitsOfGood/servicestart/issues/280), [attendance](https://github.com/GTBitsOfGood/servicestart/issues/281), [hours](https://github.com/GTBitsOfGood/servicestart/issues/282)
- **Email.** Work with an infrastructure maintainer to fix preview sender-domain registration and verify delivery from staging. Preview setup currently treats the registration error as a warning, and local Juno simulates delivery. [Preview setup](https://github.com/GTBitsOfGood/servicestart/issues/342), [staging delivery](https://github.com/GTBitsOfGood/servicestart/issues/256)
- **AI.** My mentor suggested considering a small AI chatbot that nonprofits could use to answer common questions, mainly for the team's résumé value.
