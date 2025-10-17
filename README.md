# Coding Ninjas Clone

A fully functional clone of the Coding Ninjas website built with React.js, TypeScript, Tailwind CSS, and Framer Motion.

## Features

### Pages
- **Home Page**: Hero banner, featured courses, statistics, testimonials slider, and call-to-action sections
- **Courses Page**: Complete course listing with filtering by category and price range, plus search functionality
- **Login & Signup Pages**: Form validation and responsive design with password visibility toggle
- **About Page**: Company information, values, team members, and impact statistics
- **Contact Page**: Contact form with validation, contact information, and embedded map

### UI/UX Features
- Fully responsive design (mobile-first approach)
- Dark mode toggle with persistent theme preference
- Smooth animations and transitions using Framer Motion
- Interactive hover effects and micro-interactions
- Orange, white, and dark text color theme matching Coding Ninjas branding

### Technical Features
- React Router v6 for seamless navigation
- TypeScript for type safety
- Tailwind CSS for styling
- Framer Motion for animations
- Mock data for courses stored in JSON
- Component-based architecture
- Form validation on login, signup, and contact forms

## Project Structure

```
src/
├── components/
│   ├── Navbar.tsx          # Navigation bar with mobile menu
│   ├── Footer.tsx          # Footer with links and social media
│   └── CourseCard.tsx      # Reusable course card component
├── pages/
│   ├── Home.tsx            # Homepage with hero and sections
│   ├── Courses.tsx         # Courses listing with filters
│   ├── About.tsx           # About us page
│   ├── Contact.tsx         # Contact form page
│   ├── Login.tsx           # Login page
│   └── Signup.tsx          # Signup page
├── contexts/
│   └── ThemeContext.tsx    # Dark mode context provider
├── data/
│   └── courses.json        # Mock course data
├── App.tsx                 # Main app with routing
└── main.tsx               # Application entry point
```

## Getting Started

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd project
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

4. Open your browser and navigate to the URL shown in the terminal (typically `http://localhost:5173`)

### Building for Production

To create a production build:
```bash
npm run build
```

To preview the production build:
```bash
npm run preview
```

## Technologies Used

- **React 18** - UI library
- **TypeScript** - Type safety
- **Vite** - Build tool and dev server
- **React Router v6** - Client-side routing
- **Tailwind CSS** - Utility-first CSS framework
- **Framer Motion** - Animation library
- **Lucide React** - Icon library

## Features Breakdown

### Home Page
- Eye-catching hero section with gradient background
- Statistics showcase (students, courses, placement rate)
- Featured courses preview
- Why Choose Us section with feature highlights
- Auto-rotating testimonials slider
- Call-to-action sections

### Courses Page
- Grid layout of all available courses
- Search bar for finding courses
- Sidebar filters for category and price range
- Dynamic filtering and course count
- Responsive card design with hover effects

### Authentication Pages
- Login and Signup forms with validation
- Password visibility toggle
- Form error handling
- Responsive design
- Remember me checkbox

### About Page
- Company story and mission
- Core values with icons
- Impact statistics
- Leadership team showcase

### Contact Page
- Contact form with comprehensive validation
- Contact information cards
- Embedded Google Maps
- Success message on form submission

## Dark Mode

The application includes a fully functional dark mode that:
- Persists across page refreshes using localStorage
- Toggles via sun/moon icon in navigation bar
- Applies to all pages and components
- Uses Tailwind's dark mode classes

## Customization

### Colors
The primary color scheme uses orange as the brand color. To change this, modify the color classes in:
- Component files (search for `orange-500`, `orange-600`, etc.)
- Tailwind config if you want to add custom colors

### Course Data
Update the course information in `src/data/courses.json`

### Images
Replace the Pexels stock photo URLs with your own images throughout the component files

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

This project is for educational purposes only.

## Acknowledgments

- Design inspiration from [Coding Ninjas](https://www.codingninjas.com)
- Stock images from [Pexels](https://www.pexels.com)
- Icons from [Lucide](https://lucide.dev)
