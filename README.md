# Secure_Chat_Webapp_Using_Chacha20_Algoritam


A **real‑time secure chat** that uses **ECDH (P‑256) for key exchange** and **ChaCha20‑Poly1305** for authenticated encryption, delivered over **Flask‑SocketIO** with a modern HTML/JS UI.

> Note: Project title mirrors your phrasing. The cipher used is **ChaCha20‑Poly1305** (commonly referred to as “ChaCha20”).

---

## ✨ Features

- 🔐 **End‑to‑End Encryption**: Per‑peer shared keys via ECDH; messages encrypted with ChaCha20‑Poly1305.
- ⚡ **Realtime**: WebSocket transport (Flask‑SocketIO).
- 👥 **Presence & Direct Chats**: Pick a user and start an encrypted conversation.
- 🖥️ **Clean UI**: Dark theme, message bubbles, timestamps.
- ☁️ **Deployable**: Ready for Render with `render.yaml`; local dev via `pip install -r requirements.txt`.

---

## 🧩 How it works (crypto overview)

1. **Key exchange**: each browser generates an **ECDH P‑256** keypair using Web Crypto API and shares the **public key** with the server.
2. **Shared secret**: for each peer, both sides derive the **same symmetric key** via ECDH.
3. **Message protection**: plaintext → AEAD **ChaCha20‑Poly1305** with a fresh 96‑bit nonce per message → ciphertext + tag.
4. **Integrity**: Poly1305 tag authenticates message and nonce; decryption fails if anything is modified.

---

## 🚀 Quickstart (local)

```bash
# clone
git clone https://github.com/yourusername/Secure_Chat_Webapp_Using_Chacha20_Algoritam.git
cd Secure_Chat_Webapp_Using_Chacha20_Algoritam

# install
pip install -r requirements.txt

# (optional) DH params for any server‑side DH usage
python generate_dh_params.py

# run
python Server.py
# open http://127.0.0.1:5000 in your browser
```

> Frontend pages: `templates/login.html` → `templates/chat.html`. Static assets in `static/` (`styles.css`, `chat.js`).

---

## 🗂️ Project layout

```
├── Server.py                 # Flask‑SocketIO server
├── secure_crypto.py          # Crypto helpers (Python side)
├── client_1.py               # Sample client (terminal)
├── client_2.py               # Sample client (terminal)
├── generate_dh_params.py     # Generates dh_params.pem
├── dh_params.pem             # DH parameters (generated)
├── requirements.txt          # Python deps
├── render.yaml               # Render deployment config
├── templates/
│   ├── login.html
│   └── chat.html
└── static/
    ├── styles.css
    └── chat.js
```

---

## ☁️ Deploy on Render (one‑click style)

`render.yaml` declares a **web** service that installs requirements and starts your app. After pushing this repo to GitHub:

1. Create a **new Web Service** on Render, connect your repo.
2. Confirm the detected **Python** environment and the commands from `render.yaml`.
3. Deploy; Render will build and run your server automatically.

---

## 🔐 Implementation details (browser)

- **Key generation**: Web Crypto `generateKey({ name: "ECDH", namedCurve: "P-256" }, …)`
- **Key derivation**: `deriveKey({ name: "ECDH", public }, private, { name: "ChaCha20-Poly1305", length: 256 }, …)`
- **Encryption**: `subtle.encrypt({ name: "ChaCha20-Poly1305", iv: nonce }, sharedKey, plaintext)`
- **Nonce**: 12‑byte random (`crypto.getRandomValues(new Uint8Array(12))`) per message

Tips:
- Never reuse a **nonce** with the same key.
- Clear sensitive buffers ASAP.
- Validate inputs and user identities on the server before relaying.

---

## ✅ Checklist

- [ ] Configure allowed origins / CORS for production
- [ ] Rate limit message events
- [ ] Persist user sessions (server) only if needed
- [ ] Rotate keys per session / per recipient
- [ ] Use HTTPS in production (TLS termination at host)

---

## 📄 License

Add your preferred license (e.g., MIT) here.

---

## 👤 Author

**Kishor Nair**  
M.S. Computer Science — University of Hartford  
Contact: github.com/kishornair1995
