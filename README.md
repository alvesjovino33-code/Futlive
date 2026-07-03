<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Fut Live - Assista Ao Vivo</title>
    
    <!-- Video.js CSS -->
    <link href="https://vjs.zencdn.net/8.10.0/video-js.css" rel="stylesheet" />
    <link href="https://vjs.zencdn.net/8.10.0/video-js-theme-city.css" rel="stylesheet" />

    <style>
        :root {
            --bg-color: #0b0f19;
            --card-bg: #131926;
            --primary: #00ff66;
            --primary-hover: #00cc52;
            --text: #ffffff;
            --text-secondar y: #94a3b8;
        }

        body {
            font-family: 'Segoe UI', Roboto, sans-serif;
            background-color: var(--bg-color);
            color: var(--text);
            margin: 0;
            padding: 20px;
            display: flex;
            flex-direction: column;
            min-height: 100vh;
        }

        header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 2px solid var(--card-bg);
            padding-bottom: 15px;
            margin-bottom: 25px;
        }

        #site-title {
            cursor: pointer;
            user-select: none;
            font-size: 2.2rem;
            font-weight: 800;
            color: var(--primary);
            margin: 0;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        main {
            flex: 1;
        }

        /* Grade de Jogos Estilo Futemax */
        .grid-jogos {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            gap: 20px;
            margin-bottom: 40px;
        }

        .card-jogo {
            background: var(--card-bg);
            border: 1px solid #1e293b;
            border-radius: 12px;
            overflow: hidden;
            display: flex;
            flex-direction: column;
            transition: transform 0.2s ease, border-color 0.2s ease;
        }

        .card-jogo:hover {
            transform: translateY(-2px);
            border-color: var(--primary);
        }

        .capa-jogo {
            background: linear-gradient(135deg, #1e293b 0%, #0f172a 100%);
            height: 140px;
            display: flex;
            align-items: center;
            justify-content: center;
            position: relative;
        }

        .badge-ao-vivo {
            position: absolute;
            top: 12px;
            left: 12px;
            background: #ef4444;
            color: white;
            font-size: 0.75rem;
            font-weight: bold;
            padding: 4px 8px;
            border-radius: 4px;
            text-transform: uppercase;
            animation: piscar 1.5s infinite;
        }

        @keyframes piscar {
            0% { opacity: 1; }
            50% { opacity: 0.5; }
            100% { opacity: 1; }
        }

        .info-jogo {
            padding: 15px;
            flex-grow: 1;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
        }

        .info-jogo h3 {
            margin: 0 0 6px 0;
            font-size: 1.1rem;
            line-height: 1.4;
        }

        .info-jogo p {
            color: var(--text-secondary);
            font-size: 0.85rem;
            margin: 0 0 15px 0;
        }

        .btn-assistir {
            background: var(--primary);
            color: #0b0f19;
            border: none;
            padding: 10px;
            border-radius: 6px;
            cursor: pointer;
            font-weight: bold;
            font-size: 0.9rem;
            text-align: center;
            width: 100%;
            box-sizing: border-box;
            transition: background 0.2s;
        }

        .btn-assistir:hover {
            background: var(--primary-hover);
        }

        /* TELA CHEIA VERDADEIRA PARA O PLAYER NO CELULAR */
        #modal-player {
            display: none;
            position: fixed;
            top: 0; left: 0; 
            width: 100vw; 
            height: 100vh;
            background: #000000;
            z-index: 10000;
            flex-direction: column;
            justify-content: center;
            align-items: center;
        }

        .player-conteudo {
            width: 100%;
            height: 100%;
            max-height: calc(100vh - 70px); /* Dá espaço certinho para os botões inferiores */
            display: flex;
            align-items: center;
            justify-content: center;
        }

        /* Força o Video.js a preencher toda a área disponível do player */
        .video-js {
            width: 100% !important;
            height: 100% !important;
        }

        .player-controles {
            width: 100%;
            padding: 12px;
            box-sizing: border-box;
            background: #0b0f19;
            display: flex;
            gap: 10px;
            justify-content: space-between;
        }

        /* PAINEL ADMIN */
        #modal-admin {
            display: none;
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0, 0, 0, 0.85);
            z-index: 9999;
            justify-content: center;
            align-items: center;
        }

        .modal-conteudo {
            background: var(--card-bg);
            border: 2px solid var(--primary);
            border-radius: 8px;
            padding: 25px;
            width: 90%;
            max-width: 500px;
            max-height: 85vh;
            overflow-y: auto;
        }

        .form-group { margin-bottom: 15px; }
        .form-group label { display: block; margin-bottom: 5px; color: var(--text-secondary); }
        .form-group input, .form-group select {
            width: 100%; padding: 10px; background: #0b0f19; border: 1px solid #1e293b; color: white; border-radius: 4px; box-sizing: border-box;
        }

        .btn-acao {
            flex: 1;
            padding: 12px;
            border: none;
            border-radius: 6px;
            cursor: pointer;
            font-weight: bold;
            font-size: 0.9rem;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 5px;
        }
        .btn-danger { background: #ef4444; color: white; }

        footer {
            border-top: 1px solid #1e293b;
            padding: 20px 10px;
            text-align: center;
            color: var(--text-secondary);
            font-size: 0.85rem;
        }
    </style>
</head>
<body>

    <header>
        <h1 id="site-title">Fut Live</h1>
    </header>

    <main>
        <div class="grid-jogos" id="lista-jogos">
            <!-- Os canais entram dinamicamente salvando para todos -->
        </div>
    </main>

    <!-- PLAYER COMPLETO TELA CHEIA MOBILE -->
    <div id="modal-player">
        <div class="player-conteudo">
            <video id="video-principal" class="video-js vjs-theme-city vjs-big-play-centered" controls preload="auto"></video>
        </div>
        <div class="player-controles">
            <button class="btn-acao" id="btn-atualizar-sinal" style="background: var(--primary); color: black;">🔄 Atualizar Sinal</button>
            <button class="btn-acao btn-danger" id="btn-fechar-player">❌ Fechar Sinal</button>
        </div>
    </div>

    <!-- PAINEL ADMIN -->
    <div id="modal-admin">
        <div class="modal-conteudo">
            <h2 style="color: var(--primary); margin-top: 0;">Painel de Controle</h2>
            <form id="form-jogo">
                <div class="form-group">
                    <label>Nome do Confronto</label>
                    <input type="text" id="titulo" required placeholder="Ex: Flamengo x Vasco Ao Vivo">
                </div>
                <div class="form-group">
                    <label>Campeonato / Categoria</label>
                    <input type="text" id="descricao" placeholder="Ex: Brasileirão Série A">
                </div>
                <div class="form-group">
                    <label>Tipo de Sinal</label>
                    <select id="formato">
                        <option value="application/x-mpegURL">M3U8 / HLS (Canais Ao Vivo)</option>
                        <option value="video/mp4">MP4 (Vídeo Comum)</option>
                    </select>
                </div>
                <div class="form-group">
                    <label>Link da Transmissão</label>
                    <input type="url" id="link-video" required placeholder="https://sinal.com/live.m3u8">
                </div>
                <button type="submit" class="btn-assistir" style="background: var(--primary); margin-bottom: 20px;">Cadastrar Jogo</button>
            </form>

            <div style="border-top: 1px solid #1e293b; padding-top: 15px;">
                <h3 style="font-size: 1rem; color: var(--text-secondary);">Jogos no Ar</h3>
                <div id="itens-painel"></div>
            </div>
            <button class="btn-assistir btn-danger" id="btn-fechar-admin" style="margin-top: 15px;">Fechar Painel</button>
        </div>
    </div>

    <footer>
        Esse site não transmite o jogo, apenas hospeda ele aqui. Caso trave ou cair, aperte em <strong>atualizar sinal</strong>.
    </footer>

    <!-- Firebase + Video.js integrado -->
    <script src="https://vjs.zencdn.net/8.10.0/video.min.js"></script>

    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/10.8.0/firebase-app.js";
        import { getFirestore, collection, addDoc, deleteDoc, doc, onSnapshot } from "https://www.gstatic.com/firebasejs/10.8.0/firebase-firestore.js";

        // Suas credenciais oficiais salvas e sincronizadas
        const firebaseConfig = {
            apiKey: "AIzaSyD691E5ReWBTBiGeUb-4sqiiIdJa2FeW30",
            authDomain: "fut-live-fbf44.firebaseapp.com",
            projectId: "fut-live-fbf44",
            storageBucket: "fut-live-fbf44.firebasestorage.app",
            messagingSenderId: "869688647285",
            appId: "1:869688647285:web:383db5fc0b3ecc3517623c",
            measurementId: "G-M235KJB3KE"
        };

        const app = initializeApp(firebaseConfig);
        const db = getFirestore(app);

        const modalAdmin = document.getElementById('modal-admin');
        const modalPlayer = document.getElementById('modal-player');
        const listaJogos = document.getElementById('lista-jogos');
        const itensPainel = document.getElementById('itens-painel');
        
        let playerPrincipal = videojs('video-principal');
        let sinalAtual = "";
        let formatoAtual = "";

        // LOGIN ADMINISTRADOR (Dois cliques no título)
        document.getElementById('site-title').addEventListener('dblclick', () => {
            if (prompt("Senha do Painel:") === "iago") modalAdmin.style.display = 'flex';
        });

        document.getElementById('btn-fechar-admin').addEventListener('click', () => modalAdmin.style.display = 'none');

        // ADICIONAR E SALVAR GLOBALMENTE NO BANCO
        document.getElementById('form-jogo').addEventListener('submit', async (e) => {
            e.preventDefault();
            await addDoc(collection(db, "jogos"), {
                titulo: document.getElementById('titulo').value,
                descricao: document.getElementById('descricao').value,
                formato: document.getElementById('formato').value,
                url: document.getElementById('link-video').value,
                data: new Date()
            });
            document.getElementById('form-jogo').reset();
        });

        // ESCUTADOR EM TEMPO REAL PARA TODOS OS USUÁRIOS
        onSnapshot(collection(db, "jogos"), (snapshot) => {
            listaJogos.innerHTML = "";
            itensPainel.innerHTML = "";

            snapshot.forEach((docSnap) => {
                const jogo = docSnap.data();
                const id = docSnap.id;

                const card = document.createElement('div');
                card.className = 'card-jogo';
                card.innerHTML = `
                    <div class="capa-jogo">
                        <span class="badge-ao-vivo">Ao Vivo</span>
                        <svg width="48" height="48" fill="var(--primary)" viewBox="0 0 16 16"><path d="M8 15A7 7 0 1 1 8 1a7 7 0 0 1 0 14zm0 1A8 8 0 1 0 8 0a8 8 0 0 0 0 16z"/><path d="M6.271 5.055a.5.5 0 0 1 .52.038l3.5 2.5a.5.5 0 0 1 0 .814l-3.5 2.5A.5.5 0 0 1 6 10.5v-5a.5.5 0 0 1 .271-.445z"/></svg>
                    </div>
                    <div class="info-jogo">
                        <h3>${jogo.titulo}</h3>
                        <p>${jogo.descricao || 'Partida de Futebol'}</p>
                        <button class="btn-assistir btn-play" data-url="${jogo.url}" data-format="${jogo.formato}">Assistir Ao Vivo</button>
                    </div>
                `;
                listaJogos.appendChild(card);

                const itemGerencia = document.createElement('div');
                itemGerencia.style = "display:flex; justify-content:space-between; margin-bottom:8px; background:#0b0f19; padding:8px; border-radius:4px;";
                itemGerencia.innerHTML = `<span>${jogo.titulo}</span><button class="btn-acao btn-danger btn-deletar" data-id="${id}" style="padding:4px 8px; flex:none;">Apagar</button>`;
                itensPainel.appendChild(itemGerencia);
            });

            // DISPARAR PLAYER TELA CHEIA
            document.querySelectorAll('.btn-play').forEach(btn => {
                btn.addEventListener('click', (e) => {
                    sinalAtual = e.target.getAttribute('data-url');
                    formatoAtual = e.target.getAttribute('data-format');
                    
                    modalPlayer.style.display = 'flex';
                    playerPrincipal.src({ type: formatoAtual, src: sinalAtual });
                    playerPrincipal.ready(() => {
                        playerPrincipal.play().catch(() => console.log("Aguardando interação"));
                    });
                });
            });

            // REMOVER DO BANCO GLOBAL
            document.querySelectorAll('.btn-deletar').forEach(btn => {
                btn.addEventListener('click', async (e) => {
                    if(confirm("Deseja tirar esse jogo do ar?")) {
                        await deleteDoc(doc(db, "jogos", e.target.getAttribute('data-id')));
                    }
                });
            });
        });

        // RECARGA DO SINAL SE TRAVAR
        document.getElementById('btn-atualizar-sinal').addEventListener('click', () => {
            if (sinalAtual) {
                playerPrincipal.src({ type: formatoAtual, src: sinalAtual });
                playerPrincipal.load();
                playerPrincipal.play();
            }
        });

        // FECHAR TELA DE TRANSMISSÃO
        document.getElementById('btn-fechar-player').addEventListener('click', () => {
            playerPrincipal.pause();
            modalPlayer.style.display = 'none';
        });
    </script>
</body>
</html>
