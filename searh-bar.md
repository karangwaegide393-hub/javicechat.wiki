import React from 'react';

const SearchBar = ({ searchQuery, setSearchQuery, placeholder = "Search..." }) => {
  return (
    <div className="flex items-center bg-gray-200 p-2 rounded">
      <input
        type="text"
        className="flex-1 bg-transparent outline-none px-2"
        placeholder={placeholder}
        value={searchQuery}
        onChange={(e) => setSearchQuery(e.target.value)}
      />
      <button className="bg-blue-500 text-white px-4 py-1 rounded hover:bg-blue-600">
        Search
      </button>
    </div>
  );
};

export default SearchBar;