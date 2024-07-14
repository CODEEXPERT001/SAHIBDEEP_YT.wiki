<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Live Stream from Sahibdeep_YT</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #f4f4f4;
            text-align: center;
        }
        header {
            background-color: #333;
            color: white;
            padding: 1rem;
        }
        main {
            padding: 2rem;
            text-align: center;
        }
        footer {
            background-color: #333;
            color: white;
            text-align: center;
            padding: 1rem;
            position: fixed;
            bottom: 0;
            width: 100%;
        }
        .hidden {
            display: none;
        }
    </style>
</head>
<body>
    <header>
        <h1>Live Stream from Sahibdeep_YT</h1>
    </header>
    <main>
        <div id="player"></div>
        <p id="liveStatus" class="hidden">Live Stream is currently live!</p>
        <p id="notLiveStatus">Live Stream is not currently live.</p>
    </main>
    <footer>
        <p>&copy; 2024 Sahibdeep_YT</p>
    </footer>

    <script>
        // Replace with your channel ID
        var channelId = 'sahibdeep_yt';
        var apiKey = 'YOUR_YOUTUBE_API_KEY'; // Replace with your YouTube Data API key

        // Function to check if the channel is live
        function checkLiveStatus() {
            var url = 'https://www.googleapis.com/youtube/v3/search?part=snippet&channelId=' + channelId + '&eventType=live&type=video&key=' + apiKey;

            fetch(url)
                .then(response => response.json())
                .then(data => {
                    if (data.items.length > 0) {
                        // Channel is live
                        document.getElementById('player').innerHTML = '<iframe width="640" height="360" src
