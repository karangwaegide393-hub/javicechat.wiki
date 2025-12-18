import React, { useState } from 'react';

const fakeReels = [
  {
    id: 1,
    video: "https://www.w3schools.com/html/mov_bbb.mp4",
    username: "user1",
    likes: 120,
    description: "Check out this amazing video!",
  },
];

const ReelsPage = () => {
  const [reels, setReels] = useState(fakeReels);
  const [newVideo, setNewVideo] = useState(null);
  const [description, setDescription] = useState("");

  const handleFileChange = (e) => {
    setNewVideo(e.target.files[0]);
  };

  const handleUpload = () => {
    if (!newVideo || description === "") {
      alert("Upload a video and type a description!");
      return;
    }

    const newReel = {
      id: Date.now(), // Just for unique identification; replace with backend ID
      video: URL.createObjectURL(newVideo),
      username: "current_user", // Replace with real username
      likes: 0,
      description,
    };

    setReels([newReel, ...reels]); // Add new reel to the top
    alert("Video uploaded successfully!");
  };

  return (
    <div className="bg-black min-h-screen flex flex-col items-center">
      <h1 className="text-white text-lg font-bold my-4">Reels</h1>

      {/* Video Upload */}
      <div className="mb-6">
        <input
          type="file"
          accept="video/*"
          onChange={handleFileChange}
          className="text-white"
        />
        <input
          type="text"
          value={description}
          onChange={(e) => setDescription(e.target.value)}
          placeholder="Add a description"
          className="ml-2 px-4 py-2 rounded text-gray-800"
        />
        <button
          onClick={handleUpload}
          className="ml-4 px-6 py-2 bg-blue-500 text-white rounded"
        >
          Upload Video
        </button>
      </div>

      <div className="flex-1 w-full overflow-y-scroll">
        {reels.map((reel) => (
          <div
            key={reel.id}
            className="relative mb-6 flex flex-col items-center text-white"
          >
            <video
              src={reel.video}
              autoPlay
              muted
              loop
              className="w-11/12 max-w-md h-96 rounded shadow"
            ></video>
            <div className="mt-2 px-4 w-11/12">
              <h2 className="font-bold">@{reel.username}</h2>
              <p>{reel.description}</p>
              <div className="flex space-x-4 mt-2">
                <button className="text-lg">❤️ {reel.likes} Likes</button>
                <button className="text-lg">💬 Comment</button>
                <button className="text-lg">↗️ Share</button>
              </div>
            </div>
          </div>
        ))}
      </div>
    </div>
  );
};

export default ReelsPage;