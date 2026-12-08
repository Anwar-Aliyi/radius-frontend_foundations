# Radius Training Center - Semantic Structure & Multi-Page Website

## Heading Outlines

### `website/index.html`

- H1: Welcome to Radius Training Center
- H2: Build Your Technology Skills
- H2: Why Choose Radius?
- H2: Our Training Programs

### `website/about.html`

- H1: About Radius Training Center
- H2: Who We Are
- H3: Our Mission
- H3: Our Vision
- H2: Our Values
- H2: Extra Information

### `website/services.html`

- H1: Our Training Courses
- H2: Courses
- H3: HTML Fundamentals
- H3: CSS Web Design
- H3: JavaScript Programming
- H3: Computer Skills
- H2: Start Learning

### `website/register.html`

- H1: Register for Training
- H2: Registration Form

---

## Semantic Element Choices

All four pages use `header`, `nav`, `main`, and `footer` to provide a consistent page structure. The navigation uses a label so its purpose is clear to assistive technologies.

### `website/index.html`

#### Section: Build Your Technology Skills

This section introduces Radius Training Center and explains the practical technology training it offers.

#### Section: Why Choose Radius?

This section groups the reasons learners may choose Radius Training Center.

#### Section: Our Training Programs

This section introduces the available areas of training and links to more information.

### `website/about.html`

#### Section: Who We Are

This section introduces Radius Training Center and groups its mission and vision statements.

##### Article: Our Mission

This article presents the center's mission as a standalone statement.

##### Article: Our Vision

This article presents the center's vision as a standalone statement.

#### Section: Our Values

This section highlights the values Radius Training Center encourages, including quality education, lifelong learning, and student success.

#### Section: Extra Information

This section shares an additional note about training programs introduced throughout the year.

### `website/services.html`

#### Section: Courses

This section groups the available courses. Each course has a heading and description, so learners can scan the offerings.

#### Section: Start Learning

This section encourages visitors to register their interest in a course.

### `website/register.html`

#### Section: Registration Form

This section groups the registration instructions and form. Each form control has a matching `label`, and the page provides an accessible status message for the demonstration submission.

### Div Usage

No `div` elements are used. Semantic elements such as `header`, `nav`, `main`, `section`, and `footer` describe the page structure and content more meaningfully.

---

## `strong` vs `b`

The `strong` element marks text as important. Assistive technologies can communicate this importance to users.

The `b` element draws attention to text visually without indicating that it is more important.

### Example

```html
<strong>Important notice</strong>
<b>Visually emphasized text</b>