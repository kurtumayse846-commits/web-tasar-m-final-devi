<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>PÖTİPRENS</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial, sans-serif;
}

body{
    background:#fff8f5;
}

header{
    background:#f7d7dc;
    text-align:center;
    padding:20px;
}

header h1{
    color:#7a4a3a;
    font-size:45px;
}

nav a{
    text-decoration:none;
    color:#7a4a3a;
    margin:15px;
    font-weight:bold;
}

.hero{
    background:url('https://images.unsplash.com/photo-1563729784474-d77dbb933a9e?auto=format&fit=crop&w=1500&q=80') center/cover;
    height:85vh;
    display:flex;
    justify-content:center;
    align-items:center;
}

.hero-text{
    background:rgba(255,255,255,0.85);
    padding:30px;
    border-radius:15px;
    text-align:center;
}

.hero-text h2{
    color:#7a4a3a;
    font-size:40px;
}

.hero-text p{
    margin-top:10px;
}

section{
    padding:60px 10%;
}

h2{
    text-align:center;
    margin-bottom:30px;
    color:#7a4a3a;
}

.products{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:25px;
}

.card{
    background:white;
    border-radius:15px;
    overflow:hidden;
    box-shadow:0 5px 15px rgba(0,0,0,0.1);
}

.card img{
    width:100%;
    height:250px;
    object-fit:cover;
}

.card h3{
    padding:15px;
    color:#7a4a3a;
}

.card p{
    padding:0 15px 15px;
}

.gallery{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(300px,1fr));
    gap:20px;
}

.gallery img{
    width:100%;
    height:250px;
    object-fit:cover;
    border-radius:15px;
}

footer{
    background:#f7d7dc;
    text-align:center;
    padding:20px;
}
</style>
</head>
<body>

<header>
    <h1>pötiprens</h1>
    <nav>
        <a href="#">Ana Sayfa</a>
        <a href="#">Ürünler</a>
        <a href="#">Galeri</a>
        <a href="#">İletişim</a>
    </nav>
</header>

<div class="hero">
    <div class="hero-text">
        <h2>Tatlı Hayallerin Adresi</h2>
        <p>Özel günleriniz için el yapımı pastalar ve eşsiz lezzetler.</p>
    </div>
</div>

<section>
    <h2>Popüler Ürünlerimiz</h2>

    <div class="products">

        <div class="card">
            <img src="https://images.unsplash.com/photo-1578985545062-69928b1d9587?auto=format&fit=crop&w=800&q=80">
            <h3>Çikolatalı Pasta</h3>
            <p>Belçika çikolatası ile hazırlanmış özel tarif.</p>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1464306076886-da185f6a9d05?auto=format&fit=crop&w=800&q=80">
            <h3>Çilekli Pasta</h3>
            <p>Taze meyvelerle hazırlanan hafif lezzet.</p>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1488477181946-6428a0291777?auto=format&fit=crop&w=800&q=80">
            <h3>Makaron</h3>
            <p>Fransız usulü rengarenk makaronlar.</p>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1519869325930-281384150729?auto=format&fit=crop&w=800&q=80">
            <h3>Cupcake</h3>
            <p>Vanilyalı ve çikolatalı özel cupcake çeşitleri.</p>
        </div>

    </div>
</section>

<section>
    <h2>Pastanemizden Kareler</h2>

    <div class="gallery">
        <img src="https://images.unsplash.com/photo-1551024601-bec78aea704b?auto=format&fit=crop&w=900&q=80">
        <img src="https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?auto=format&fit=crop&w=900&q=80">
        <img src="https://images.unsplash.com/photo-1519671482749-fd09be7ccebf?auto=format&fit=crop&w=900&q=80">
    </div>
</section>

<section>
    <h2>Hakkımızda</h2>
    <p style="text-align:center;">
        Pötiprens, her gün taze üretilen pastaları ve özel tarifleriyle
        misafirlerine unutulmaz bir deneyim sunar.
    </p>
</section>

<footer>
    <p>📍 Paris | 📞 1234 | <p>
</footer>

</body>
</html>
''')

<section>
    <h2>Müşteri Yorumları</h2>

    <div style="text-align:center; margin-bottom:20px;">
        <input type="text" id="name" placeholder="İsim">
        <input type="text" id="comment" placeholder="Yorum">
        <button id="addBtn">Ekle</button>
    </div>

    <div id="posts"></div>
</section>

<script>
const postsDiv = document.getElementById("posts");

async function getPosts() {
    const response = await fetch("https://jsonplaceholder.typicode.com/posts?_limit=5");
    const data = await response.json();

    postsDiv.innerHTML = "";

    data.forEach(post => {
        postsDiv.innerHTML += `
            <div style="background:white;padding:15px;margin:10px;border-radius:10px;">
                <h3>${post.title}</h3>
                <p>${post.body}</p>

                <button onclick="updatePost(${post.id})">
                    Güncelle
                </button>

                <button onclick="deletePost(${post.id})">
                    Sil
                </button>
            </div>
        `;
    });
}

async function addPost() {

    const name = document.getElementById("name").value;
    const comment = document.getElementById("comment").value;

    const response = await fetch(
        "https://jsonplaceholder.typicode.com/posts",
        {
            method: "POST",
            headers: {
                "Content-Type": "application/json"
            },
            body: JSON.stringify({
                title: name,
                body: comment
            })
        }
    );

    const data = await response.json();

    alert("Yorum eklendi!");

    getPosts();
}

async function deletePost(id) {

    await fetch(
        `https://jsonplaceholder.typicode.com/posts/${id}`,
        {
            method: "DELETE"
        }
    );

    alert("Yorum silindi!");
    getPosts();
}

async function updatePost(id) {

    await fetch(
        `https://jsonplaceholder.typicode.com/posts/${id}`,
        {
            method: "PUT",
            headers: {
                "Content-Type": "application/json"
            },
            body: JSON.stringify({
                title: "Güncellenmiş Yorum",
                body: "Bu yorum güncellendi."
            })
        }
    );

    alert("Yorum güncellendi!");
    getPosts();
}

document
.getElementById("addBtn")
.addEventListener("click", addPost);

getPosts();
</script>
