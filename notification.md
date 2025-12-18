import React, { useState, useEffect } from 'react';

const Notification = ({ messages }) => {
  const [visibleMessages, setVisibleMessages] = useState([]);

  useEffect(() => {
    if (messages.length > 0) {
      // Add incoming messages to visible notifications
      setVisibleMessages([...visibleMessages, ...messages]);

      // Automatically remove messages after a few seconds
      const timer = setTimeout(() => {
        setVisibleMessages((prev) => prev.slice(1));
      }, 5000); // Dismiss after 5 seconds

      return () => clearTimeout(timer);
    }
  }, [messages]);

  return (
    <div className="fixed top-4 right-4 space-y-3">
      {visibleMessages.map((msg, index) => (
        <div
          key={index}
          className="bg-blue-500 text-white p-4 rounded shadow-md animate-slide-down"
        >
          {msg}
        </div>
      ))}
    </div>
  );
};

export default Notification;![alt](url)