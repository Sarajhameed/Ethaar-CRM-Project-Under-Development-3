# Ethaar CRM

A comprehensive Customer Relationship Management (CRM) system built with modern web technologies for managing client relationships, programs, and services.

## Features

- Client management and tracking
- Program administration
- Appointment scheduling
- Expense tracking
- Reporting and analytics
- Volunteer management
- Workshop coordination
- Distribution management

## Technologies Used

- **Frontend**: React 18 with TypeScript
- **Build Tool**: Vite
- **Styling**: Tailwind CSS with shadcn/ui components
- **Backend**: Supabase
- **Maps**: Leaflet with React Leaflet
- **Charts**: Recharts
- **Testing**: Vitest with Playwright
- **Linting**: ESLint

## Getting Started

### Prerequisites

- Node.js (v18 or higher)
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd ethaar-compass-main
```

2. Install dependencies:
```bash
npm install
```

3. Set up environment variables:
Create a `.env` file in the root directory with your Supabase credentials and other required environment variables.

4. Start the development server:
```bash
npm run dev
```

The application will be available at `http://localhost:8080`.

### Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint
- `npm run test` - Run tests
- `npm run test:watch` - Run tests in watch mode

## Project Structure

```
src/
├── components/          # Reusable UI components
│   ├── ui/             # shadcn/ui components
│   └── ...
├── pages/              # Page components
├── contexts/           # React contexts
├── hooks/              # Custom React hooks
├── lib/                # Utilities and data
├── integrations/       # External service integrations
└── ...
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Run tests and linting
5. Submit a pull request

## License

This project is private and proprietary.
