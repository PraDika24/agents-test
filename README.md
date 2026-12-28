# Onboarding

- **koordinator**: menerima permintaan dan membagi tugas
- **peneliti**: mengerjakan riset

## 1. Persiapan

- Git for Windows terpasang di Windows (untuk login GitHub)
- nvm terpasang di WSL
- Diundang sebagai *collaborator* di repo ini
- API key model AI milik sendiri

## 2. Pasang OpenClaw

```bash
nvm install 24
nvm alias default 24
npm install -g openclaw@latest
openclaw onboard --install-daemon
```

## 3. Clone Repo ini dari GitHub

```bash
git clone https://github.com/PraDika24/agents-test.git ~/agent-tim
```


## 4. Daftarkan agent

```bash
openclaw agents add koordinator --workspace ~/agent-tim/agents/koordinator
openclaw agents add peneliti --workspace ~/agent-tim/agents/peneliti
openclaw agents list
```

Lewati jika agent sudah terdaftar.

## 5. Aktifkan komunikasi antar-agent

Gabungkan bagian ini ke `~/.openclaw/openclaw.json` (jangan timpa seluruh file):

```json5
{
  tools: {
    sessions: { visibility: "all" },
    agentToAgent: { enabled: true, allow: ["koordinator", "peneliti"] },
  },
}
```

Lalu:

```bash
openclaw config validate
openclaw gateway restart
```

## 6. Tes

```bash
openclaw agent --agent koordinator --message "Minta peneliti mencari 3 ide nama untuk tim kita"
```

## Kerja bareng

```bash
cd ~/agent-tim
git switch master && git pull
git switch -c fitur-nama-fitur
# edit file, lalu tes
git add .
git status
git commit -m "Jelaskan perubahannya"
git push -u origin fitur-nama-fitur
```

Buat **Pull Request** di GitHub, minta teman mengecek, lalu *merge*. Setelah `git pull`, mulai sesi baru dengan `/new`.

## Struktur proyek

```
~/agent-tim/                   # repo, dibagikan lewat GitHub
├── README.md
├── .gitignore
└── agents/
    ├── koordinator/
    │   ├── AGENTS.md          # cara kerja
    │   ├── SOUL.md            # kepribadian
    │   ├── IDENTITY.md        # identitas
    │   ├── TOOLS.md           # catatan alat
    │   ├── KNOWLEDGE.md       # pengetahuan tim (dibagikan)
    │   ├── skills/
    │   ├── USER.md            # lokal
    │   ├── MEMORY.md          # lokal: ingatan jangka panjang
    │   └── memory/            # lokal: catatan harian
    └── peneliti/              # susunan sama, isinya terpisah

~/.openclaw/                   # di luar repo, tidak dibagikan
├── openclaw.json
├── credentials/
└── agents/<nama-agent>/       # login model dan sesi
```

`KNOWLEDGE.md` dan `skills/` dibuat sendiri. File memory muncul setelah agent mulai menyimpan ingatan.

## Memory

- **Setiap agent punya memory sendiri.** Ingatan `koordinator` tidak otomatis diketahui `peneliti`, jadi konteks harus disertakan saat mengirim tugas.
- **Setiap komputer juga terpisah.** Memory tidak ikut Git, sehingga ingatan agent di komputermu berbeda dengan milik temanmu.
- **Pengetahuan bersama** ditulis di `KNOWLEDGE.md`. File ini per agent, jadi salin ke keduanya jika sama-sama perlu. Tambahkan di `AGENTS.md`: "Baca KNOWLEDGE.md di awal sesi."
- **Cadangkan memory** secara terpisah, karena tidak tersimpan di GitHub.

## Jangan di-commit

`USER.md`, `MEMORY.md`, `memory/`, `.env`, API key, token, dan isi `~/.openclaw/`.

## Jika bermasalah

```bash
openclaw doctor
openclaw logs --follow
```
