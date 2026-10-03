# HTML & CSS Markup Validation

## W3C Markup Validation Results
The `index.html` source code and live deployment were validated using the **W3C Markup Validation Service** (validator.w3.org).

![Validation Screenshot](validation-screenshot.png)

## Validation Discussion & Findings
- **Markup Conformance:** All standard HTML5 elements, semantic containers, structural hierarchy tags, and closed tags passed without structural errors.
- **Babel CDN Script Tag Notice:** The validator flagged a non-standard script attribute notice regarding `<script type="text/babel">`. This is expected behavior for in-browser Babel compilation, which transpiles React JSX syntax directly inside the browser for client-side evaluation without requiring a separate server build pipeline.