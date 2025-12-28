# Portfolio Website

A modern, responsive portfolio website showcasing your skills, experience, projects, and education.

## Features

- 🎨 Modern and clean design with gradient accents
- 📱 Fully responsive (mobile, tablet, desktop)
- ⚡ Smooth scrolling and animations
- 🎯 Interactive navigation with active section highlighting
- 📧 Contact form (ready for backend integration)
- 🌙 Dark theme optimized for readability

## Sections

1. **Hero Section** - Introduction and call-to-action buttons
2. **About** - Personal information and statistics
3. **Skills** - Technical skills organized by category
4. **Experience** - Work experience timeline
5. **Projects** - Portfolio projects showcase
6. **Education** - Academic background
7. **Contact** - Contact form and information

## Getting Started

### Prerequisites

- A modern web browser
- A text editor (VS Code, Sublime Text, etc.)

### Installation

1. Clone or download this repository
2. Open `index.html` in your web browser
3. Or use a local server:
   ```bash
   # Using Python
   python -m http.server 8000
   
   # Using Node.js (if you have http-server installed)
   npx http-server
   ```

## Customization

### Update Your Information

1. **Personal Details**: Edit the hero section in `index.html`
   - Change name, title, and description
   - Update social media links

2. **About Section**: Modify the about text and statistics

3. **Skills**: Update skill categories and tags in the skills section

4. **Experience**: Add your work experience in the timeline format

5. **Projects**: Add your projects with descriptions, technologies, and links

6. **Education**: Update your educational background

7. **Contact**: 
   - Update contact information (email, phone, location)
   - Update social media links
   - Connect the contact form to a backend service

### Styling

- Colors can be customized in `styles.css` using CSS variables in the `:root` selector
- Modify fonts, spacing, and other design elements as needed

### Colors

The portfolio uses a dark theme with the following color scheme:
- Primary: Indigo (#6366f1)
- Secondary: Purple (#8b5cf6)
- Accent: Cyan (#06b6d4)
- Background: Dark slate (#0f172a)

## Contact Form

The contact form is currently set up with frontend validation. To make it functional:

1. Connect it to a backend service (Node.js, Python Flask/Django, etc.)
2. Or use a service like Formspree, EmailJS, or similar
3. Update the form submission handler in `script.js`

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

This project is open source and available for personal use.

## Notes

- Remember to update all placeholder content with your actual information
- Add your resume PDF link in the navigation or contact section
- Update social media links with your actual profiles
- Consider adding a downloadable resume button

