<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Valentine Plan - Special Invitation</title>
    <style>
        :root {
            --pink: #ff4d6d;
            --dark-pink: #c9184a;
            --soft-pink: #ffdae0;
        }
        
        body { 
            margin: 0;
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            background-color: var(--soft-pink);
            font-family: 'Poppins', sans-serif;
            overflow: hidden;
        }

        /* Falling Hearts */
        .heart {
    position: fixed;
    top: -20px;
    z-index: 9999; /* Pastikan angkanya sangat tinggi supaya di depan card */
    user-select: none;
    pointer-events: none;
    animation: fall linear forwards;
}	
        @keyframes fall { to { transform: translateY(110vh) rotate(360deg); } }

        /* Card Container */
        .card {
            background: white;
            padding: 30px;
            border-radius: 30px;
            box-shadow: 0 15px 35px rgba(255, 75, 110, 0.2);
            text-align: center;
            max-width: 900px;
            width: 90%;
            transition: all 0.3s ease;
            position: relative;
            z-index: 10;
            max-height: 90vh;
            overflow-y: auto;
        }

        .screen { display: none; flex-direction: column; align-items: center; }
        .active { display: flex; }

        h1 { color: #d63384; font-size: 22px; margin-bottom: 20px; }
        h3 { color: #444; }
        
        /* Tombol Styling */
        .btn-group {
            display: flex;
            justify-content: center;
            align-items: center;
            gap: 20px;
            min-height: 150px;
            position: relative;
            width: 100%;
        }

        button {
            padding: 12px 25px;
            font-size: 18px;
            font-weight: bold;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            transition: all 0.2s ease;
        }

        #yesBtn { background-color: var(--pink); color: white; z-index: 10; }
        #noBtn { background-color: #adb5bd; color: white; position: relative; }

        /* Map Styling */
        .map-container { width: 100%; margin-top: 10px; }
        .continent-group { cursor: pointer; transition: 0.3s; }
        .continent-group:hover { filter: drop-shadow(0 0 10px var(--pink)); }
        .continent-label { font-size: 20px; font-weight: 900; fill: white; pointer-events: none; text-shadow: 2px 2px 4px rgba(0,0,0,0.5); }

        /* Modal */
        #modal-overlay {
            position: fixed; top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0,0,0,0.85); display: none; justify-content: center; align-items: center; z-index: 2000;
        }
        .modal-content {
            background: white; border-radius: 25px; width: 350px; overflow: hidden;
            animation: popIn 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            text-align: center;
        }
        @keyframes popIn { from { transform: scale(0.5); opacity: 0; } to { transform: scale(1); opacity: 1; } }
        .restaurant-banner { width: 100%; height: 200px; background-size: cover; background-position: center; }
        .modal-body { padding: 20px; }
        .small-text { font-size: 13px; color: #888; margin-bottom: 15px; display: block; }

        .meme-img { width: 250px; border-radius: 15px; margin: 15px 0; }
    </style>
</head>
<body>

<div class="card" id="mainCard">
    <div id="screen-vday" class="screen active">
        <div class="gif-container">
            <img id="mainGif" src="https://media.tenor.com/YkRvXolfP-wAAAAM/libee-youu-yess.gif" style="width:150px; border-radius:20px;">
        </div>
        <h1>Will you be my Valentine? ❤️</h1>
        <div class="btn-group">
            <button id="yesBtn" onclick="goToMap()">Yes!</button>
            <button id="noBtn" onmouseover="handleNo()" onclick="handleNo()">No</button>
        </div>
    </div>

    <div id="screen-map" class="screen">
        <h1>Yayyy! Lagi kepengen makanan dari benua mana? 🥰</h1>
        <div class="map-container">
            <svg viewBox="0 0 1000 500">
                <g class="continent-group" onclick="alert('Yahh belum ada opsi untuk Amerika')">
                    <rect x="50" y="50" width="240" height="400" rx="20" fill="#e67e22" />
                    <text x="170" y="250" class="continent-label" text-anchor="middle">AMERIKA</text>
                </g>
                <g class="continent-group" onclick="showScreen('q-europe-1')">
                    <rect x="320" y="50" width="230" height="180" rx="20" fill="#3498db" />
                    <text x="435" y="145" class="continent-label" text-anchor="middle">EUROPE</text>
                </g>
                <g class="continent-group" onclick="alert('Yahh belum ada opsi untuk Afrika')">
                    <rect x="320" y="250" width="230" height="200" rx="20" fill="#333" />
                    <text x="435" y="355" class="continent-label" text-anchor="middle">AFRICA</text>
                </g>
                <g class="continent-group" onclick="showScreen('q-asia-1')">
                    <rect x="580" y="50" width="370" height="300" rx="20" fill="#f1c40f" />
                    <text x="765" y="205" class="continent-label" text-anchor="middle">ASIA</text>
                </g>
                <g class="continent-group" onclick="alert('Yahh belum ada opsi untuk Australia')">
                    <rect x="640" y="380" width="260" height="90" rx="20" fill="#2ecc71" />
                    <text x="770" y="430" class="continent-label" text-anchor="middle">AUSTRALIA</text>
                </g>
            </svg>
        </div>
    </div>

    <div id="q-europe-1" class="screen">
        <h3>Hanya ada satu opsi untuk ini, yakin?</h3>
        <div style="display:flex; gap:15px; margin-top:20px;">
            <button style="background:var(--pink); color:white" onclick="showScreen('q-europe-2')">Yakin</button>
            <button style="background:#adb5bd; color:white" onclick="showScreen('screen-map')">Hmm ga yakin</button>
        </div>
    </div>

    <div id="q-europe-2" class="screen">
        <h3>Gak mau coba explore benua lain dulu?</h3>
        <div style="display:flex; gap:15px; margin-top:20px;">
            <button style="background:var(--pink); color:white" onclick="showScreen('screen-map')">Gas, explore yang lain dulu</button>
            <button style="background:#adb5bd; color:white" onclick="showScreen('q-europe-3')">Ga mau explore</button>
        </div>
    </div>

    <div id="q-europe-3" class="screen">
        <h3>Yakin kah 100%? Asia keknya menarik juga</h3>
        <div style="display:flex; gap:15px; margin-top:20px;">
            <button style="background:var(--pink); color:white" onclick="showScreen('screen-map')">Iyaa deh, coba explore</button>
            <button style="background:#adb5bd; color:white" onclick="showPopup('Osteria Gia', 'https://bitte-design.com/_next/image?url=https%3A%2F%2Fcmsbybitte.bitte-design.com%2Fstorage%2Fimages%2Fpost%2Fkc8g8OOVvYmqXWI8C8JPDgU7WsZuHE4Lnbv6Fu6y.jpg&w=3840&q=75')">Fix udah yakin</button>
        </div>
    </div>

    <div id="q-asia-1" class="screen">
        <h3>Mau makanan berkuah?</h3>
        <div style="display:flex; gap:15px; margin-top:20px;">
            <button style="background:var(--pink); color:white" onclick="showScreen('q-asia-familiar')">Mau!</button>
            <button style="background:#adb5bd; color:white" onclick="showScreen('q-asia-rempah')">Ga dulu</button>
        </div>
    </div>

    <div id="q-asia-familiar" class="screen">
        <h3>Kamu mau makanan yang familiar atau coba yang baru?</h3>
        <div style="display:flex; gap:15px; margin-top:20px;">
            <button style="background:var(--pink); color:white" onclick="showPopup('Suji Suan Cai Yu', 'https://i.gojekapi.com/darkroom/gofood-indonesia/v2/images/uploads/2d9224e6-31d5-4829-a6f4-51f712f9e0a6_Go-Biz_20240103_153151.jpeg')">Yang familiar aja</button>
            <button style="background:#adb5bd; color:white" onclick="showPopup('Chong Qing Hot Pot', 'https://dynamic-media-cdn.tripadvisor.com/media/photo-o/1a/0a/d1/01/hot-pot-speciality.jpg?w=900&h=500&s=1')">Gas yang baru</button>
        </div>
    </div>

    <div id="q-asia-rempah" class="screen">
        <h3>Apakah kamu suka makanan berempah?</h3>
        <div style="display:flex; gap:15px; margin-top:20px;">
            <button style="background:var(--pink); color:white" onclick="showPopup('Remboelan', 'https://image.idntimes.com/post/20230903/370492988-18307156384105239-8602637916822519873-n-96a1ed2d7126f62352f4341cd0c6f342.jpg')">Suka!</button>
            <button style="background:#adb5bd; color:white" onclick="showScreen('q-asia-sushiro')">Ga dulu</button>
        </div>
    </div>

    <div id="q-asia-sushiro" class="screen">
        <h3>Okee deh, makanan ini ada nasinya dikit sih, jadi kamu cuma bisa makan tanpa nasi atau salad aja. Yakin?</h3>
        <div style="display:flex; gap:15px; margin-top:20px;">
            <button style="background:var(--pink); color:white" onclick="showPopup('Sushiro', 'https://sushiro.co.id/wp-content/themes/sushiro/assets/images/webp/banner-home-mob.webp')">Yakin, gapapa lah</button>
            <button style="background:#adb5bd; color:white" onclick="showScreen('screen-map')">Jangan deh</button>
        </div>
    </div>

    <div id="screen-final" class="screen">
        <h1>Yayyy! Can't wait for tomorrow! 🥰✨</h1>
        <img class="meme-img" src="https://portalnews.stekom.ac.id/media/17508/cinta-membuat-kita-bisa-semangat-menjalani-hidup.jpg">
        <p>See you! ❤️</p>
    </div>
</div>

<div id="modal-overlay">
    <div class="modal-content">
        <div id="resto-img" class="restaurant-banner"></div>
        <div class="modal-body">
            <h2 id="resto-name">Resto Name</h2>
            <span class="small-text">Apakah kamu gas dengan opsi ini? Kalau gas, screenshot hasilnya dan kirim ke Ryan yaa </span>
            <div style="display:flex; gap:10px; justify-content:center;">
                <button style="background:var(--pink); color:white; padding:10px 20px;" onclick="closeModal(true)">Gas!</button>
                <button style="background:#adb5bd; color:white; padding:10px 20px;" onclick="closeModal(false)">Ulang deh</button>
            </div>
        </div>
    </div>
</div>

<script>
    let yesFontSize = 18;
    const gifs = [
        "https://ih1.redbubble.net/image.5415201119.9946/bg,f8f8f8-flat,750x,075,f-pad,750x1000,f8f8f8.jpg",
        "https://i.pinimg.com/236x/c7/49/3a/c7493a90e8bd1af025656322e4919f1c.jpg",
        "https://i.imgflip.com/4vrsfz.png",
        "https://i.namu.wiki/i/7SO2FDuNnzmK_kE68K_wceSKJqoW8-E4vQnJE3uAItSdqFbjbwHMgITRfWLnssiT7MLWzTz3n6nBedGTFFC1EA.webp",
        "https://i.pinimg.com/564x/7a/ae/98/7aae982911ab7dc173340a2370512fd6.jpg"
    ];
setInterval(createHeart, 300);
    function handleNo() {
        const noBtn = document.getElementById('noBtn');
        const yesBtn = document.getElementById('yesBtn');
        const mainGif = document.getElementById('mainGif');

        const x = Math.random() * (window.innerWidth - noBtn.offsetWidth - 50);
        const y = Math.random() * (window.innerHeight - noBtn.offsetHeight - 50);
        
        noBtn.style.position = 'fixed';
        noBtn.style.left = x + 'px';
        noBtn.style.top = y + 'px';

        yesFontSize += 10;
        yesBtn.style.fontSize = yesFontSize + 'px';
        yesBtn.style.padding = (yesFontSize * 0.6) + 'px ' + (yesFontSize * 1.2) + 'px';

        const randomGif = gifs[Math.floor(Math.random() * gifs.length)];
        mainGif.src = randomGif;
    }

    function showScreen(screenId) {
        document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
        document.getElementById(screenId).classList.add('active');
    }

function goToMap() {
    const iframe = document.getElementById('youtubeAudio');
    
    // Trik kirim perintah ke YouTube API buat unmute dan play
    iframe.contentWindow.postMessage('{"event":"command","func":"unMute","args":""}', '*');
    iframe.contentWindow.postMessage('{"event":"command","func":"playVideo","args":""}', '*');

    // Logic pindah layar yang sudah ada
    const noBtn = document.getElementById('noBtn');
    if(noBtn) noBtn.style.display = 'none';
    showScreen('screen-map');
    
    // Jika hearts belum nyala dari awal, nyalakan di sini
    if(typeof createHeart === "function") {
        setInterval(createHeart, 300);
    }
}

function createHeart() {
    const heart = document.createElement('div');
    heart.classList.add('heart');
    heart.innerHTML = '❤️';
    heart.style.left = Math.random() * 100 + 'vw';
    // Variasi ukuran biar lebih natural
    heart.style.fontSize = (Math.random() * 20 + 20) + 'px';
    // Variasi kecepatan jatuh
    heart.style.animationDuration = (Math.random() * 3 + 2) + 's'; 
    document.body.appendChild(heart);
    
    // Hapus elemen setelah jatuh biar ga menuhin memori
    setTimeout(() => {
        heart.remove();
    }, 5000);
}

    function showPopup(name, imgUrl) {
        document.getElementById('resto-name').innerText = name;
        document.getElementById('resto-img').style.backgroundImage = `url('${imgUrl}')`;
        document.getElementById('modal-overlay').style.display = 'flex';
    }

    function closeModal(isGas) {
        document.getElementById('modal-overlay').style.display = 'none';
        if(isGas) showScreen('screen-final');
        else showScreen('screen-map');
    }
</script>

<div style="display:none">
    <iframe id="youtubeAudio" 
            width="0" height="0" 
            src="https://www.youtube.com/embed/FusIKjztap8?enablejsapi=1&autoplay=1&mute=1" 
            frameborder="0" 
            allow="autoplay">
    </iframe>
</div>

</body>
</html>
