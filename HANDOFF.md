# MedSuyo PH — Project Handoff

## Project overview
MedSuyo PH is a medicine information and availability website concept that presents medicine listings and reported pharmacy availability. It does not sell, prescribe, or recommend medicines.

## Page architecture
- `index.html` — Home page and project introduction.
- `about.html` — About the project, goals, and accessibility focus.
- `services.html` — Searchable medicine cards, reported availability labels, pharmacy listing details, and a medicine request form. The separate catalogue-review table has been removed.
- `media.html` — Audio introduction and a MedSuyo PH information photo panel.
- `contact.html` — Contact and feedback form.

Every page uses a shared semantic header, primary navigation, main region, footer, skip link, and one page-level H1. The current navigation link uses `aria-current="page"`.

## Design and implementation
- Forest-green, cream, and off-white palette retained from the original MedSuyo PH concept.
- Shared styles are in `css/style.css`; shared interactions and the medicine data are in `js/script.js`.
- BEM-style component classes are used for the updated page layouts and medicine cards.
- Home and About are designed to fit a typical desktop viewport without vertical scrolling; on smaller screens, scrolling remains available rather than clipping content.
- Media and Contact use a flexible page layout so the footer stays at the bottom when there is spare viewport space.
- Services is intentionally vertically scrollable because its medicine directory and request form require more room.

## Medicine listings and data accuracy
The Services page includes 22 illustrative medicine listings. Ten additions include Paracetamol, Cetirizine, Loratadine, Ibuprofen, Mefenamic Acid, Omeprazole, Loperamide, Oral Rehydration Salts, Carbocisteine, and Salbutamol. Pharmacy names, availability statuses, and update labels in the included data are illustrative and must be replaced with verified participating-pharmacy information before public launch.

## Media assets
- Place `medsuyo-introduction.mp3` and/or `medsuyo-introduction.ogg` in `audio/`.
- Place `media-photo.jpg` in `images/` to populate the photo box on the Media page.
- Add `logo.png` in `images/` if replacing the plus-sign logo.

## Forms and functionality
The included front-end currently records medicine requests in the visitor’s browser and displays a confirmation message; the contact form also displays an on-page confirmation. To receive submissions centrally, connect both forms to a secure backend or trusted form service, configure an administrator destination, and publish an appropriate privacy notice before public launch.

## Accessibility and quality audit
The pages include semantic landmarks, skip links, descriptive labels, native form validation, visible keyboard focus, responsive layouts, and accessible status text. Run Lighthouse in Chrome after adding the final image/audio assets and publishing the site. Save the actual Lighthouse screenshot as `lighthouse-accessibility.png` in the repository root and include it in the final submission packet. A Lighthouse score has not been claimed or pre-generated.
