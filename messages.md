import React from 'react';

const MessagesPage = () => {
  return (
    <div className="min-h-screen bg-gray-100 flex flex-col items-center justify-center">
      <div className="bg-white p-8 rounded shadow-md w-full max-w-3xl">
        <h1 className="text-2xl font-bold text-blue-600 mb-4">Your Messages</h1>
        <p className="text-gray-700 mb-6">This is the messages page where you can see all your conversations.</p>
        <div className="flex flex-col space-y-4">
          <div className="p-4 bg-gray-100 rounded shadow-md">
            <h2 className="text-lg font-medium">Alice Green</h2>
            <p className="text-gray-600">Hey, how are you doing today?</p>
          </div>
          <div className="p-4 bg-gray-100 rounded shadow-md">
            <h2 className="text-lg font-medium">John Doe</h2>
            <p className="text-gray-600">Don't forget the meeting tomorrow at 10</p>
          </div>
          <div className="p-4 bg-gray-100 rounded shadow-md">
            <h2 className="text-lg font-medium">JaviceChat Support</h2>
            <p className="text-gray-600">How can we assist you today?</p>
          </div>
        </div>
      </div>
    </div>
  );
};

export default MessagesPage;