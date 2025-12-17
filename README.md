# 🚀 GitMsg AI

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Vue.js](https://img.shields.io/badge/Vue.js-3.x-green)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-38B2AC)
![Google Gemini](https://img.shields.io/badge/AI-Google_Gemini-8E75B2)

**GitMsg AI**, yazılım geliştirme süreçlerinde geliştiricilerin en sık yaşadığı "commit mesajı bulma" problemini çözen, yapay zeka destekli akıllı bir asistandır.

Bu proje, **Nurettin Şenyer** ve **Ömer DURMUŞ** hocalarımız tarafından verilen "Agentic Workflow Challenge" kapsamında, "Backend-Less" (Sunucusuz) mimari ve yapay zeka entegrasyonu deneyimlemek amacıyla geliştirilmiştir.

---

## 🎯 Proje Amacı ve Çözüm

Yazılımcılar genellikle kod yazmaya odaklanır ve dokümantasyon veya commit mesajlarını sona bırakır. Bu durum, "fix bug", "update" gibi anlamsız mesajların ortaya çıkmasına neden olur.

**GitMsg AI:**
1.  Geliştiricinin yaptığı işi kaba taslak (doğal dilde) alir.
2.  **Google Gemini AI** motorunu kullanarak analitik bir değerlendirme yapar.
3.  **Conventional Commits** standartlarına uygun, emojili ve kurumsal olmak üzere 3 farklı varyasyonda profesyonel mesaj üretir.


---

## 🛠️ Kullanılan Teknolojiler

* **Frontend Framework:** Vue.js + Vite (Hızlı ve hafif mimari)
* **Styling:** Tailwind CSS (Modern ve Responsive tasarım)
* **AI Engine:** Google Gemini API (Gemini Pro Modeli)
* **Icon Set:** Lucide Icons

---

## 🚀 Kurulum ve Çalıştırma

Bu projeyi kendi bilgisayarınızda çalıştırmak için aşağıdaki adımları izleyin:

1.  **Repoyu klonlayın:**
    ```bash
    git clone [https://github.com/KULLANICI_ADIN/gitmsg-ai.git](https://github.com/KULLANICI_ADIN/gitmsg-ai.git)
    cd gitmsg-ai
    ```

2.  **Gerekli paketleri yükleyin:**
    ```bash
    npm install
    ```

3.  **API Anahtarını Ayarlayın:**
    * `src/App.vue` dosyasını açın.
    * `const API_KEY = "..."` satırına kendi Google Gemini API anahtarınızı yapıştırın.
    * *(Anahtar almak için: [Google AI Studio](https://aistudio.google.com/))*

4.  **Projeyi Başlatın:**
    ```bash
    npm run dev
    ```

---

## 🤖 Nasıl Çalışır? (AI Prompt Mühendisliği)

Proje, Google AI Studio üzerinde tasarlanan özel bir "System Instruction" ile çalışır. Model, bir "DevOps Uzmanı" gibi davranmaya programlanmıştır.

**Örnek Senaryo:**
* **Girdi:** "Giriş sayfasındaki butonu düzelttim ve rengini mavi yaptım."
* **AI Çıktısı:** `feat: 💄 update login button style to blue`

---

## 👏 Teşekkürler

Bu projenin geliştirilmesindeki vizyonları ve rehberlikleri için **Dr. Nurettin Şenyer** ve **Dr. Ömer DURMUŞ** hocalarıma teşekkür ederim.

---

Developed with ❤️ by [mehmet korkan]
