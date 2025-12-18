import React from 'react';
import { Link } from 'react-router-dom';

const Sidebar = () => {
  return (
    <div className="h-screen w-64 bg-blue-500 text-white flex flex-col">
      <div className="p-4 text-2xl font-bold text-center">
        JaviceChat
      </div>
      <nav className="flex flex-col mt-6 space-y-4 px-4">
        <Link
          to="/"
          className="py-2 px-4 hover:bg-blue-600 rounded text-lg"
        >
          Home
        </Link>
        <Link
          to="/login"
          className="py-2 px-4 hover:bg-blue-600 rounded text-lg"
        >
          Login
        </Link>
        <Link
          to="/register"
          className="py-2 px-4 hover:bg-blue-600 rounded text-lg"
        >
          Register
        </Link>
        <Link
          to="/chat"
          className="py-2 px-4 hover:bg-blue-600 rounded text-lg"
        >
          Chat
        </Link>
        <Link
          to="/profile"
          className="py-2 px-4 hover:bg-blue-600 rounded text-lg"
        >
          Profile
        </Link>
      </nav>
    </div>
  );
};

export default Sidebar;