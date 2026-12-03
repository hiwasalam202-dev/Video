
<!DOCTYPE html>
<html>
<head>
  <title>add video</title>
  <style>
    body {
      background: #111;
      color: white;
      font-family: Arial;
      text-align: center;
      padding: 30px;
    }

    video {
      width: 90%;
      max-width: 800px;
      border-radius: 12px;
      margin-top: 25px;
    }

    input {
      margin-top: 25px;
    }
  </style>
</head>
<body>

  <h1>My Video Website</h1>
  <p>Choose a video to watch</p>

  <input type="file" accept="video/*"
    onchange="playVideo(event)">

  <br>

  <video id="player" controls></video>

  <script>
    function playVideo(event) {
      const file = event.target.files[0];
      if (file) {
        const video = document.getElementById("player");
        video.src = URL.createObjectURL(file);
        video.play();
      }
    }
  </script>

</body>
</html>
<button onclick="saveChanges()">Save Changes</button><script>
function saveChanges() {
    localStorage.setItem("websiteSaved", "true");
    alert("Changes saved successfully!");
}
</script>
