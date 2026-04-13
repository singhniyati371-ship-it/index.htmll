<!DOCTYPE html>  <html lang="en">  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0">  
    <title>IG Story Viewer - Private Stories</title>  
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">  
    <style>  
        * {  
            margin: 0;  
            padding: 0;  
            box-sizing: border-box;  
        }  body {  
        font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;  
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);  
        min-height: 100vh;  
        display: flex;  
        align-items: center;  
        justify-content: center;  
    }  

    .container {  
        background: rgba(255, 255, 255, 0.95);  
        backdrop-filter: blur(10px);  
        border-radius: 20px;  
        box-shadow: 0 20px 40px rgba(0,0,0,0.1);  
        padding: 40px;  
        max-width: 500px;  
        width: 90%;  
        text-align: center;  
    }  

    .logo {  
        font-size: 2.5em;  
        background: linear-gradient(45deg, #f09433 0%,#e6683c 25%,#dc2743 50%,#cc2366 75%,#bc1888 100%);  
        -webkit-background-clip: text;  
        -webkit-text-fill-color: transparent;  
        margin-bottom: 10px;  
    }  

    h1 {  
        color: #333;  
        margin-bottom: 30px;  
        font-size: 1.8em;  
    }  

    .input-group {  
        position: relative;  
        margin-bottom: 25px;  
    }  

    input[type="text"] {  
        width: 100%;  
        padding: 15px 20px 15px 50px;  
        border: 2px solid #e1e5e9;  
        border-radius: 50px;  
        font-size: 16px;  
        outline: none;  
        transition: all 0.3s ease;  
        background: #f8f9fa;  
    }  

    input[type="text"]:focus {  
        border-color: #667eea;  
        background: white;  
        box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);  
    }  

    .input-icon {  
        position: absolute;  
        left: 18px;  
        top: 50%;  
        transform: translateY(-50%);  
        color: #666;  
    }  

    .btn {  
        width: 100%;  
        padding: 15px;  
        background: linear-gradient(45deg, #667eea 0%, #764ba2 100%);  
        color: white;  
        border: none;  
        border-radius: 50px;  
        font-size: 16px;  
        font-weight: 600;  
        cursor: pointer;  
        transition: all 0.3s ease;  
        margin-bottom: 20px;  
    }  

    .btn:hover {  
        transform: translateY(-2px);  
        box-shadow: 0 10px 25px rgba(102, 126, 234, 0.4);  
    }  

    .btn:disabled {  
        opacity: 0.6;  
        cursor: not-allowed;  
        transform: none;  
    }  

    .stories-container {  
        display: none;  
        margin-top: 30px;  
    }  

    .story-item {  
        background: white;  
        border-radius: 15px;  
        padding: 20px;  
        margin-bottom: 15px;  
        box-shadow: 0 5px 15px rgba(0,0,0,0.08);  
        border-left: 4px solid #667eea;  
        text-align: left;  
    }  

    .story-header {  
        display: flex;  
        align-items: center;  
        margin-bottom: 10px;  
    }  

    .story-avatar {  
        width: 40px;  
        height: 40px;  
        border-radius: 50%;  
        background: linear-gradient(45deg, #f09433, #e6683c);  
        display: flex;  
        align-items: center;  
        justify-content: center;  
        color: white;  
        font-weight: bold;  
        margin-right: 12px;  
    }  

    .story-username {  
        font-weight: 600;  
        color: #333;  
    }  

    .story-time {  
        margin-left: auto;  
        color: #666;  
        font-size: 0.9em;  
    }  

    .story-preview {  
        position: relative;  
        height: 200px;  
        background: linear-gradient(45deg, #ff9a9e 0%, #fecfef 50%, #fecfef 100%);  
        border-radius: 12px;  
        overflow: hidden;  
        display: flex;  
        align-items: center;  
        justify-content: center;  
        color: #666;  
        font-size: 1.1em;  
    }  

    .story-video {  
        background: linear-gradient(45deg, #a8edea 0%, #fed6e3 100%);  
    }  

    .loading {  
        display: none;  
        margin: 20px 0;  
    }  

    .spinner {  
        border: 3px solid #f3f3f3;  
        border-top: 3px solid #667eea;  
        border-radius: 50%;  
        width: 40px;  
        height: 40px;  
        animation: spin 1s linear infinite;  
        margin: 0 auto 10px;  
    }  

    @keyframes spin {  
        0% { transform: rotate(0deg); }  
        100% { transform: rotate(360deg); }  
    }  

    .disclaimer {  
        background: #fff3cd;  
        border: 1px solid #ffeaa7;  
        border-radius: 10px;  
        padding: 15px;  
        margin-top: 20px;  
        font-size: 0.9em;  
        color: #856404;  
    }  

    @media (max-width: 480px) {  
        .container {  
            padding: 30px 20px;  
        }  
    }  
</style>

</head>  
<body>  
    <div class="container">  
        <div class="logo">  
            <i class="fab fa-instagram"></i>  
        </div>  
        <h1>Private Story Viewer</h1>  <div class="disclaimer">  
        <strong>⚠️ Educational Demo:</strong> This tool simulates story viewing.   
        Actual private stories require Instagram authentication and login.  
    </div>  

    <div class="input-group">  
        <i class="fas fa-user input-icon"></i>  
        <input type="text" id="username" placeholder="Enter Instagram username..." maxlength="30">  
    </div>  

    <button class="btn" onclick="viewStories()">  
        <i class="fas fa-eye"></i> View Private Stories  
    </button>  

    <div class="loading" id="loading">  
        <div class="spinner"></div>  
        <p>Fetching stories...</p>  
    </div>  

    <div class="stories-container" id="storiesContainer">  
        <!-- Stories will be populated here -->  
    </div>  
</div>  

<script>  
    // Demo story data (simulated)  
    const demoStories = [  
        {  
            username: "john_doe",  
            avatar: "JD",  
            type: "image",  
            time: "2h ago",  
            preview: "📸 Beautiful sunset photo"  
        },  
        {  
            username: "john_doe",  
            avatar: "JD",  
            type: "video",  
            time: "1h ago",  
            preview: "🎥 Behind the scenes"  
        },  
        {  
            username: "john_doe",  
            avatar: "JD",  
            type: "image",  
            time: "30m ago",  
            preview: "🌅 Night city vibes"  
        }  
    ];  

    function viewStories() {  
        const username = document.getElementById('username').value.trim();  
        const loading = document.getElementById('loading');  
        const storiesContainer = document.getElementById('storiesContainer');  
        const btn = document.querySelector('.btn');  

        if (!username) {  
            alert('Please enter a username!');  
            return;  
        }  

        // Show loading  
        btn.disabled = true;  
        btn.innerHTML = '<i class="fas fa-spinner fa-spin"></i> Loading...';  
        loading.style.display = 'block';  
        storiesContainer.style.display = 'none';  

        // Simulate API delay  
        setTimeout(() => {  
            // Hide loading  
            loading.style.display = 'none';  
            btn.disabled = false;  
            btn.innerHTML = '<i class="fas fa-eye"></i> View Private Stories';  

            // Show demo stories  
            displayStories(username);  
        }, 2000);  
    }  

    function displayStories(username) {  
        const storiesContainer = document.getElementById('storiesContainer');  
        storiesContainer.innerHTML = '';  

        demoStories.forEach(story => {  
            const storyElement = document.createElement('div');  
            storyElement.className = 'story-item';  
            storyElement.innerHTML = `  
                <div class="story-header">  
                    <div class="story-avatar">${story.avatar}</div>  
                    <div class="story-username">${username}</div>  
                    <div class="story-time">${story.time}</div>  
                </div>  
                <div class="story-preview ${story.type === 'video' ? 'story-video' : ''}">  
                    ${story.preview}  
                </div>  
            `;  
            storiesContainer.appendChild(storyElement);  
        });  

        storiesContainer.style.display = 'block';  
        storiesContainer.scrollIntoView({ behavior: 'smooth' });  
    }  

    // Enter key support  
    document.getElementById('username').addEventListener('keypress', function(e) {  
        if (e.key === 'Enter') {  
            viewStories();  
        }  
    });  

    // Auto-focus input  
    document.getElementById('username').focus();  
</script>

</body>  
</html>  Give me this in website link form
