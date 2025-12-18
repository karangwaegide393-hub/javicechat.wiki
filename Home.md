

const HomePage = () => {
  return (
    <div className="bg-gray-100 min-h-screen flex items-center justify-center">
      <div className="bg-white p-8 rounded-lg shadow-md max-w-2xl">
        <h1 className="text-3xl font-bold text-center text-blue-600 mb-4">Welcome to JaviceChat</h1>
        <p className="text-gray-700 text-lg text-center">
          Chat with friends, join communities, and stay connected in real-time. JaviceChat is designed for lightning-fast messaging and teamwork.
        </p>
        <div className="mt-6 flex justify-center">
          <a href="/register" className="px-6 py-2 bg-blue-500 text-white text-lg font-medium rounded-md hover:bg-blue-600">
            Get Started
          </a>
        </div>
      </div>
    </div>
  );
};

export default HomePage;