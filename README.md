# Gowtham S - Professional Portfolio

A modern, responsive portfolio website built with React showcasing my professional experience, skills, and projects as a Full Stack Software Engineer.

## Live Demo

Visit: [Your Portfolio URL]

## Features

✨ **Responsive Design** - Works seamlessly on desktop, tablet, and mobile devices
🎨 **Modern UI** - Clean, professional design with smooth animations
📱 **Mobile Optimized** - Touch-friendly navigation and optimized performance
🚀 **Fast Loading** - Optimized assets and lazy loading
📊 **Comprehensive Sections** - About, Skills, Experience, Projects, Education, Awards, Contact
🔗 **Social Links** - Direct links to GitHub, LinkedIn, and email
📧 **Contact Form** - Integrated email contact form

## Sections

1. **Hero** - Eye-catching introduction with social links
2. **About** - Professional summary and key highlights
3. **Skills** - Organized by category (Languages, Backend, Frontend, DevOps, etc.)
4. **Experience** - Work history with detailed achievements
5. **Projects** - Featured projects with technologies and impact
6. **Education** - Academic background and coursework
7. **Awards** - Recognition and achievements
8. **Contact** - Contact information and message form

## Technology Stack

- **Frontend**: React 18
- **Styling**: CSS3 with modern features (Grid, Flexbox, Gradients)
- **Build Tool**: Create React App
- **Icons**: React Icons
- **Fonts**: Google Fonts (Inter)

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn

### Installation

1. **Clone the repository**
```bash
git clone <repository-url>
cd profile
```

2. **Install dependencies**
```bash
npm install
```

3. **Start the development server**
```bash
npm start
```

The application will open at [http://localhost:3000](http://localhost:3000)

### Build for Production

```bash
npm run build
```

This creates an optimized production build in the `build` folder.

## Deployment

### Option 1: Vercel (Recommended)

1. **Install Vercel CLI**
```bash
npm i -g vercel
```

2. **Deploy**
```bash
vercel
```

### Option 2: Netlify

1. **Using Netlify CLI**
```bash
npm i -g netlify-cli
netlify deploy
```

2. **Or drag and drop**
   - Build the project: `npm run build`
   - Upload the `build` folder to Netlify

### Option 3: GitHub Pages

1. **Add to package.json**
```json
"homepage": "https://yourusername.github.io/profile"
```

2. **Install gh-pages**
```bash
npm install --save-dev gh-pages
```

3. **Add deploy scripts to package.json**
```json
"predeploy": "npm run build",
"deploy": "gh-pages -d build"
```

4. **Deploy**
```bash
npm run deploy
```

### Option 4: Firebase Hosting

1. **Install Firebase CLI**
```bash
npm i -g firebase-tools
```

2. **Initialize Firebase**
```bash
firebase init hosting
firebase deploy
```

## Customization

### Update Personal Information

Edit the component files to update your information:

- **Personal Details**: `src/components/Hero.jsx`
- **Skills**: `src/components/Skills.jsx`
- **Experience**: `src/components/Experience.jsx`
- **Projects**: `src/components/Projects.jsx`
- **Education**: `src/components/Education.jsx`
- **Contact**: `src/components/Contact.jsx`

### Modify Colors

Update CSS variables in `src/index.css`:

```css
:root {
  --primary-color: #2563eb;
  --secondary-color: #1e40af;
  --accent-color: #f59e0b;
  /* ... more variables */
}
```

### Update Social Links

Edit contact links in `src/components/Hero.jsx` and `src/components/Contact.jsx`

## Performance Optimization

- Optimized bundle size with code splitting
- Smooth scrolling and animations
- SEO-friendly structure
- Fast loading times

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## File Structure

```
profile/
├── public/
│   └── index.html
├── src/
│   ├── components/
│   │   ├── Header.jsx
│   │   ├── Hero.jsx
│   │   ├── About.jsx
│   │   ├── Skills.jsx
│   │   ├── Experience.jsx
│   │   ├── Projects.jsx
│   │   ├── Education.jsx
│   │   ├── Awards.jsx
│   │   ├── Contact.jsx
│   │   ├── Footer.jsx
│   │   └── [CSS files]
│   ├── App.jsx
│   ├── App.css
│   ├── index.js
│   └── index.css
├── package.json
├── .gitignore
└── README.md
```

## Available Scripts

### `npm start`
Runs the app in development mode at [http://localhost:3000](http://localhost:3000)

### `npm run build`
Builds the app for production to the `build` folder

### `npm test`
Runs the test suite

### `npm run eject`
**Note**: this is a one-way operation!

## License

This project is open source and available under the MIT License.

## Contact

- **Email**: gowtham11101998@gmail.com
- **Phone**: +91 8618344579
- **GitHub**: [github.com/gowthams007](https://github.com/gowthams007)
- **LinkedIn**: [linkedin.com/in/gowtham-s-336062199](https://linkedin.com/in/gowtham-s-336062199)

## Support

If you have any questions or need help with deployment, feel free to reach out!

---

**Last Updated**: May 2026
