import React from 'react';

const ProfilePage = () => {
  return (
    <div className="min-h-screen bg-gray-100 flex flex-col items-center justify-center">
      <div className="bg-white p-8 rounded shadow-md">
        <h1 className="text-2xl font-bold text-blue-600 mb-4">User Profile</h1>
        <p className="text-gray-700 mb-4">Welcome to your profile page!</p>
        <p className="text-gray-700">Here you can manage your account settings and view your details.</p>
      </div>
    </div>
  );
};

export default ProfilePage;