# Animated Dashboard UI with Motion and Tailwind CSS

This project is a complete, responsive dashboard user interface built with React. It features a clean, modern layout and smooth animations powered by `motion` and `tailwindcss`. The highlight is a fully animated, collapsible sidebar.

[![Live Demo](https://img.shields.io/badge/Live_Demo-View_Here-blue?style=for-the-badge)](https://aman-shahi-dev.github.io/dashboard-component)

## Features

-   **Animated Collapsible Sidebar**: The sidebar smoothly animates between open and closed states.
-   **Staggered Animations**: Navigation links in the sidebar animate in and out with a subtle staggered effect.
-   **Clean Dashboard Layout**: The main content area includes sections for stats, charts (placeholders), and a recent activity feed.
-   **Performant Animations**: Built with `motion` for efficient, hardware-accelerated animations.
-   **Modern Styling**: Styled entirely with `tailwindcss` for a clean and responsive design.
-   **Iconography**: Uses icons from the `@tabler/icons-react` library.
-   **GitHub Pages Deployment**: Pre-configured for easy deployment.

## Technologies Used

-   **[React](https://react.dev/)**: For building the user interface.
-   **[Vite](https://vitejs.dev/)**: For frontend tooling and development server.
-   **[Motion](https://motion.dev/)**: For all animations.
-   **[Tailwind CSS](https://tailwindcss.com/)**: For the entire styling system.
-   **[@tabler/icons-react](https://tabler-icons.io/)**: For UI icons.
-   **[gh-pages](https://www.npmjs.com/package/gh-pages)**: For deploying to GitHub Pages.

## How It Works

The application is primarily split into two components:

1.  **`Sidebar.jsx`**: This component manages its own state (`isOpen`). It uses `motion` variants to orchestrate the animations for resizing the sidebar container (`sidebarVariant`) and staggering the appearance/disappearance of the navigation links (`ulParentVariants` and `childVariants`).
2.  **`App.jsx`**: This serves as the main layout, holding the `Sidebar` and the main content area. It also features a top-level `motion.div` to provide a fade-in animation for the entire application on load.

## Getting Started Locally

### Prerequisites

You need to have [Node.js](https://nodejs.org/) and [npm](https://www.npmjs.com/) installed on your machine.

### Running the Project

1.  **Clone the repository**:
    ```bash
    git clone <your-repository-url>
    ```

2.  **Navigate to the project directory**:
    ```bash
    cd dashboard-component
    ```

3.  **Install dependencies**:
    ```bash
    npm install
    ```

4.  **Start the development server**:
    ```bash
    npm run dev
    ```