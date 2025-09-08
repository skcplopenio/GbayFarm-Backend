import { useState } from "react"; import { Home, Calendar, Users, FileText, Settings, LogOut } from "lucide-react";

export default function App() { const [isLoggedIn, setIsLoggedIn] = useState(false); const [activePage, setActivePage] = useState("Dashboard");

// Pages Content const renderPage = () => { switch (activePage) { case "Dashboard": return ( <div> <h2 className="text-xl font-bold mb-4">Dashboard</h2> <div className="grid grid-cols-3 gap-4"> <div className="bg-white shadow rounded-2xl p-4">Payment to Receive</div> <div className="bg-white shadow rounded-2xl p-4">Total Occupied Rooms</div> <div className="bg-white shadow rounded-2xl p-4">Available Rooms</div> </div> </div> ); case "Booking": return ( <div> <h2 className="text-xl font-bold mb-4">Booking</h2> <div className="bg-white shadow rounded-2xl p-4">Booking Table Here</div> </div> ); case "Front Desk": return ( <div> <h2 className="text-xl font-bold mb-4">Front Desk</h2> <div className="bg-white shadow rounded-2xl p-4">Check-in / Check-out Management</div> </div> ); case "Reports": return ( <div> <h2 className="text-xl font-bold mb-4">Reports</h2> <div className="bg-white shadow rounded-2xl p-4">Generate Reports</div> </div> ); case "Guests": return ( <div> <h2 className="text-xl font-bold mb-4">Guest Profiles</h2> <div className="bg-white shadow rounded-2xl p-4">Guest Information</div> </div> ); case "Settings": return ( <div> <h2 className="text-xl font-bold mb-4">Settings</h2> <div className="bg-white shadow rounded-2xl p-4">System Settings</div> </div> ); default: return null; } };

// Login Page (Google Sign-in only) if (!isLoggedIn) { return ( <div className="flex items-center justify-center min-h-screen bg-green-100"> <div className="bg-white shadow-xl rounded-2xl p-8 w-full max-w-md text-center"> <h1 className="text-2xl font-bold text-green-700 mb-6"> Gbay Farm Staycation </h1> <p className="mb-6 text-gray-600">Login with your Gmail account to continue</p> <button onClick={() => setIsLoggedIn(true)} className="w-full flex items-center justify-center gap-2 bg-red-500 text-white font-semibold py-2 rounded-lg hover:bg-red-600" > <svg
xmlns="http://www.w3.org/2000/svg"
viewBox="0 0 48 48"
className="w-5 h-5"
> <path
fill="#EA4335"
d="M24 9.5c3.54 0 6.71 1.22 9.21 3.6l6.85-6.85C35.9 2.8 30.47 0 24 0 14.62 0 6.51 5.38 2.69 13.11l7.98 6.19C12.6 13.52 17.9 9.5 24 9.5z"
/> <path
fill="#4285F4"
d="M46.1 24.5c0-1.61-.15-3.15-.43-4.65H24v9.08h12.5c-.54 2.9-2.16 5.37-4.59 7.05l7.04 5.45C43.79 37.02 46.1 31.15 46.1 24.5z"
/> <path
fill="#FBBC05"
d="M10.67 28.3c-.48-1.42-.75-2.94-.75-4.5s.27-3.08.75-4.5l-7.98-6.19C.95 16.15 0 20 0 23.8c0 3.8.95 7.65 2.69 10.69l7.98-6.19z"
/> <path
fill="#34A853"
d="M24 48c6.47 0 11.9-2.13 15.87-5.8l-7.04-5.45c-2 1.35-4.54 2.12-8.83 2.12-6.1 0-11.4-4.02-13.33-9.6l-7.98 6.19C6.51 42.62 14.62 48 24 48z"
/> </svg> Sign in with Google </button> </div> </div> ); }

// Main Layout After Login return ( <div className="flex min-h-screen bg-gray-100"> {/* Sidebar */} <aside className="w-64 bg-green-700 text-white p-6 space-y-6"> <h2 className="text-2xl font-bold">Gbay Farm</h2> <nav className="space-y-4"> <button onClick={() => setActivePage("Dashboard")} className="flex items-center gap-2 hover:text-gray-200"> <Home size={18} /> Dashboard </button> <button onClick={() => setActivePage("Booking")} className="flex items-center gap-2 hover:text-gray-200"> <Calendar size={18} /> Booking </button> <button onClick={() => setActivePage("Front Desk")} className="flex items-center gap-2 hover:text-gray-200"> <Users size={18} /> Front Desk </button> <button onClick={() => setActivePage("Reports")} className="flex items-center gap-2 hover:text-gray-200"> <FileText size={18} /> Reports </button> <button onClick={() => setActivePage("Guests")} className="flex items-center gap-2 hover:text-gray-200"> <Users size={18} /> Guests </button> <button onClick={() => setActivePage("Settings")} className="flex items-center gap-2 hover:text-gray-200"> <Settings size={18} /> Settings </button> </nav> <button onClick={() => setIsLoggedIn(false)} className="flex items-center gap-2 hover:text-gray-200"> <LogOut size={18} /> Logout </button> </aside>

{/* Main Content */}
  <main className="flex-1 p-8">{renderPage()}</main>
</div>

); }

