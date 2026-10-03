# Mobile Responsiveness & Form Validation Demonstrations

---

## Part 1: Mobile Responsiveness & Grid Implementation

### Demonstration & Layout Adaptability
The application is fully responsive and adapts seamlessly across device viewports:

- **Desktop View (Wide Screen):** Renders a multi-column product layout (3 cards per row), expanded navigation links, and a persistent shopping cart indicator in the header.
- **Mobile View (Small Screen / Mobile Devices):** Collapses navigation links into a clean vertical slide-out menu via Bootstrap's `navbar-toggler` hamburger icon. Product cards dynamically shift into a single vertical column (`col-12`) for effortless touch scrolling.

### Bootstrap 5 Grid & Utility Integration
- **Responsive Grid Breakpoints:** Utilized `col-12 col-md-6 col-lg-4` on product cards to automatically re-flow cards based on screen width.
- **Flexbox Utilities:** Leveraged `d-flex`, `justify-content-between`, and `align-items-center` for consistent element alignment across device sizes.
- **Collapsible Navigation:** Implemented Bootstrap's JavaScript collapse utility (`navbar-collapse`) so small screens maintain unobstructed access to main pages without crowding the header.

---

## Part 2: Account Creation & Form Validation

### Demonstration Video
Watch the full mobile responsiveness and form validation walk-through here:
[Phil's Grills - Mobile & Account Validation Demonstration Video](https://youtube.com/shorts/aK6RjheGfJ8?is=APwJKVtmlL_Sk2ls)

### Form Validation Implementation Details
The registration form in `CreateAccountView` uses React state (`formData` and `errors`) to perform client-side input validation before submission:

1. **Empty Field Test:** Submitting an empty form triggers required error messages under mandatory inputs (Username, Email, Password, First/Last Name, Zip Code).
2. **Format & Pattern Validation (Regex):**
   - **Email:** Enforces standard syntax via `/\S+@\S+\.\S+/`.
   - **Zip Code:** Requires a valid 5-digit US postal code via `/^\d{5}$/`.
   - **Phone Number:** Validates 10-digit numerical entries.
   - **Password Strength:** Enforces a minimum length of 6 characters.
3. **Successful Submission:** Displays a confirmation alert upon passing all validation checks and resets input fields cleanly.