<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Live Stream from Sahibdeep_YT</title>
    <script src="https://www.youtube.com/iframe_api"></script>
    <script src="https://apis.google.com/js/api.js"></script>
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
        #player-container {
            position: relative;
            width: 640px; /* Adjust width as needed */
            height: 360px; /* Adjust height as needed */
            margin: 0 auto;
        }
        #status {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            font-size: 1.5rem;
            color: #333;
        }
    </style>
</head>
<body>
    <header>
        <h1>Live Stream from Sahibdeep_YT</h1>
    </header>
    <main>
        <div id="player-container">
            <div id="status">Loading...</div>
        </div>
    </main>
    <footer>
        <p>&copy; 2024 Sahibdeep_YT</p>
    </footer>

    <script>
        var channelId = 'UCmFcRm_sBg1kGbKsmZiR1RQ';
        var apiKey = 'AIzaSyB7pbdWhSBnlQ7Axkd96e0oFY78BisHdzI';

        var player;
        var checkInterval;

        function onYouTubeIframeAPIReady() {
            player = new YT.Player('player-container', {
                height: '360',
                width: '640',
                videoId: '',
                playerVars: {
                    'autoplay': 1,
                    'controls': 0,
                    'showinfo': 0,
                    'modestbranding': 1,
                    'rel': 0,
                    'fs': 0
                },
                events: {
                    'onReady': onPlayerReady,
                    'onStateChange': onPlayerStateChange
                }
            });
        }

        function onPlayerReady(event) {
            checkLiveStatus();
        }

        function onPlayerStateChange(event) {
            if (event.data == YT.PlayerState.ENDED || event.data == YT.PlayerState.PAUSED) {
                clearInterval(checkInterval);
                document.getElementById('status').innerText = 'Stream ended';
                attemptReconnect();
            }
        }

        function checkLiveStatus() {
            checkInterval = setInterval(function() {
                gapi.client.youtube.search.list({
                    part: 'snippet',
                    channelId: 'UCmFcRm_sBg1kGbKsmZiR1RQ',
                    eventType: 'live',
                    type: 'video'
                }).then(function(response) {
                    if (response.result.items.length > 0) {
                        var liveVideoId = response.result.items[0].id.videoId;
                        player.loadVideoById(liveVideoId);
                        document.getElementById('status').innerText = 'Live';
                    } else {
                        document.getElementById('status').innerText = 'No live stream found';
                        attemptReconnect();
                    }
                }, function(err) {
                    console.error('Error fetching live status:', err);
                    attemptReconnect();
                });
            }, 1000); // Check every 1 second
        }

        function attemptReconnect() {
            setTimeout(function() {
                checkLiveStatus();
            }, 1000); // Attempt to reconnect every 1 second
        }

        // Load the YouTube API and initialize the player
        function loadYouTubeAPI() {
            gapi.client.setApiKey(apiKey);
            gapi.client.load('youtube', 'v3', function() {
                onYouTubeIframeAPIReady();
            });
        }

        // Initialize YouTube API loading
        loadYouTubeAPI();
    </script>
</body>
</html>
