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
