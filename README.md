
<h1 align="center">
	Memeland - Social Media dApp - React Native - Firebase
</h1>


## Mobile App (Android & IOS)

https://github.com/user-attachments/assets/0eae9edf-ec1f-40be-b603-0049e04899b3

## Web App


https://github.com/user-attachments/assets/eb211db2-5182-4a72-a6cc-e5b21dbb387c



<h1 align="center">
	ScreenShots
</h1>
<p align="center">
	<img src="https://github.com/ShahrozAtiq/Memeland-Socail-Media-App-React-Native/blob/main/1.png">
	<img src="https://github.com/ShahrozAtiq/Memeland-Socail-Media-App-React-Native/blob/main/2.png">
</p>


## Discription
A Web3-powered meme sharing social contest dApp where users can log in using their email or crypto wallets to participate in daily meme contests. Each day features a new theme, and users can upload one meme per day that matches it. The admin panel allows control over daily limits for posts and likes, as well as contest settings. All memes are automatically moderated before being visible to ensure quality and safety. Users can like, comment, and follow others, explore memes filtered by contest themes, and engage with the community. Winners are determined based on a defined set of criteria and rewarded with Web3 tokens. The platform also integrates Google AdSense ads for monetization, providing a sustainable revenue model. Built on a secure, scalable, and decentralized backend, the dApp ensures transparency, fairness, and seamless performance for all users.
# MemeVerse – Web3 Meme Sharing Social Contest App

## 1. **Overview**
A Web3-powered meme sharing social contest dApp where users can log in using their **email** or **crypto wallets** to participate in **daily meme contests**.  
Each day features a new theme, and users can upload one meme per day that matches it.  
All memes are automatically moderated before being visible to ensure **quality and safety**.  
Users can **like, comment, follow others**, and explore memes by daily contest themes.  
Built with **React Native, Expo, and React Native Web**, the same codebase powers both **mobile and web platforms**.  
The app integrates **Firebase** and **Thirdweb** for secure, scalable, and decentralized functionality.

---

## 2. **User Authentication**
- Log in using **email/password** or **Web3 crypto wallets** (via Thirdweb).  
- Smooth onboarding with **Firebase Authentication** for traditional users.  
- **Linked identity support** between Web2 and Web3 accounts.  

---

## 3. **Daily Meme Contests**
- A **new theme every day** for creative participation.  
- Each user can **upload one meme per day** per theme.  
- Automatic **daily reset** for contest participation.  
- Transparent contest flow with **public visibility** of submissions.  

---

## 4. **Meme Uploads & Moderation**
- Users upload memes as **images only (no GIFs)**.  
- Files are securely stored using **Firebase Storage**.  
- Automated moderation system ensures safe and relevant content.  
- Only approved memes appear publicly in the daily feed.  

---

## 5. **Engagement & Community**
- Users can **like, comment, and follow** others.  
- **Daily like limits** enforced via Firebase Cloud Functions for fairness.  
- Real-time updates for likes, comments, and new posts using **Firestore listeners**.  
- Explore memes filtered by **theme, popularity, or recency**.  

---

## 6. **Contests & Rewards**
- Contest winners determined based on **engagement metrics**.  
- Rewarded through **Web3 token integration** using Thirdweb.  
- Fair and transparent selection ensures trust and community growth.  

---

## 7. **Monetization**
- Integrated **Google AdSense** ads for sustainable revenue.  
- Ads shown in feed with minimal user disruption.  
- Supports **sponsored contests** and **branded challenges**.  

---

## 8. **Architecture & Security**
- **React Native + Expo + React Native Web** single codebase for cross-platform deployment.  
- **Firebase Firestore** for scalable and secure real-time data.  
- **Firebase Cloud Functions** handle POST, DELETE, and limited GET requests with safety rules.  
- **Thirdweb SDK** for secure wallet connections and token handling.  
- Decentralized logic ensures **fairness, transparency, and performance**.  

---

## 9. **User Profiles**
- Customizable profiles showing **username, bio, and profile image**.  
- Displays **uploaded memes, followers, and earned tokens**.  
- Simple and interactive design for personal branding.  

---

## 10. **Notifications & Activity**
- **Real-time notifications** for likes, comments, follows, and contest results.  
- Personalized **activity feed** for engagement tracking.  
- Push notifications for **daily contests** and **reward updates**.  

---

## 11. **UI/UX**
- Built with a **modern, minimal, and responsive** interface.  
- **Dark and light themes** supported.  
- **Infinite scrolling** meme feed and smooth animations.  
- Optimized for both **mobile and desktop** viewing experiences.  

---

## 12. **Fair Play & Safety**
- All user actions validated through **secure Cloud Functions**.  
- Rate limits prevent spam and fake engagement.  
- Content moderation ensures community standards are upheld.  
- Transparent and verifiable Web3 interactions.

---

**Tech Stack:**  
React Native · Expo · React Native Web · Firebase (Auth, Firestore, Storage, Cloud Functions) · Thirdweb · Google AdSense  

**Platform:**  
Web · Android · iOS


## ✅ Core Features (Already Implemented)
- [x] Email and Web3 (Thirdweb) authentication  
- [x] Daily meme contest system  
- [x] Meme uploads with moderation  
- [x] Likes, comments, and follows  
- [x] Firebase integration (Auth, Firestore, Storage, Cloud Functions)  
- [x] Google AdSense integration  
- [x] React Native + Expo + React Native Web unified codebase  
- [x] Real-time notifications for likes and comments  
- [x] Trending section for popular memes  
- [x] User search functionality (by username)  

---

## 🧑‍💻 Upcoming Features (To Build Next)

### 1. **User Status & Stories**
- [ ] Add short-lived “Status” or “Story” feature (images/videos expire after 24h).  
- [ ] Allow users to react to statuses with emojis or quick replies.  
- [ ] Display user activity (online/offline, last seen).  

---

### 2. **Chat & Messaging System**
- [ ] Direct user-to-user chat (1:1 private messaging).  
- [ ] Group chat for community or theme-based discussions.  
- [ ] Real-time chat with Firestore or Stream SDK.  
- [ ] Support for image and meme sharing in chat.  
- [ ] Push notifications for new messages.  

---

### 3. **Admin Panel**
- [ ] Dashboard to view and manage all users and memes.  
- [ ] Content moderation controls (approve/remove memes).  
- [ ] Analytics overview (user growth, daily uploads, engagement stats).  
- [ ] Manage ads, reward settings, and daily contest themes.  
- [ ] User report management and ban/unban tools.  

---

### 4. **Multiple Image Upload Support**
- [ ] Enable users to upload **multiple images** per meme post (carousel-style).  
- [ ] Image preview before uploading.  
- [ ] Automatic compression and size validation for faster uploads.  
- [ ] Post navigation with swipe gestures (mobile optimized).  

---

## 🧠 Advanced / Optional Features (Highly Recommended)

### 5. **Notification System Expansion**
- [ ] Push notifications for follows, replies, and new contests.  
- [ ] Notification preferences in user settings.  

---

### 6. **Explore & Discovery**
- [ ] Personalized “For You” feed (AI-based recommendation).  
- [ ] Search by hashtag or meme caption.  
- [ ] Advanced filters (newest, most liked, theme-based).  

---

### 7. **User Profiles 2.0**
- [ ] Editable profile banner and social links.  
- [ ] Display achievements, badges, and token rewards.  

---

### 8. **Gamification**
- [ ] Reward users with **XP or token points** for activity (posting, liking, winning).  
- [ ] Introduce **leaderboards** for top creators.  
- [ ] Weekly contests with unique NFT rewards.  

---

### 9. **Monetization & Rewards Expansion**
- [ ] Integrate wallet payouts for token rewards.  
- [ ] Enable NFT minting for top memes.  
- [ ] Add premium membership or ad-free experience.  

---

### 10. **Performance & Security**
- [ ] Optimize Firestore queries and Cloud Functions costs.  
- [ ] Add offline caching for meme feeds.  
- [ ] Strengthen security with Firebase Rules and token validation.  

---

## 🌐 Future Expansion Ideas
- [ ] Implement multi-language support.  
- [ ] Create a web dashboard for analytics and moderation.  
- [ ] Add meme editing tools (text overlay, watermark, stickers).  
- [ ] Integrate short-form video meme support (Reels/TikTok-style).  
- [ ] AI meme caption generator for content suggestions.  


## Contact Me

Contact me for any Feedback or questions

<table>
  <tr>
    <td align="center" width="500px">
      <a href="https://www.upwork.com/freelancers/~01c437b099d917194b" title="View my Upwork profile">
        <img src="https://img.icons8.com/external-tal-revivo-shadow-tal-revivo/48/null/external-upwork-a-global-freelancing-platform-where-professionals-connect-and-collaborate-remotely-logo-shadow-tal-revivo.png" alt="Upwork Icon" width="60" height="60"/>
      </a>
    </td>
    <td align="center" width="500px">
      <a href="https://www.fiverr.com/shahrozatiq" title="View my Fiverr profile">
        <img src="https://ml.globenewswire.com/Resource/Download/dcc91863-eeb0-4879-a556-9f7608b19744" alt="Fiverr Icon" width="60" height="60"/>
      </a>
    </td>
    <td align="center" width="500px">
      <a href="mailto:shahrozatiq123@gmail.com" title="Send me an email">
        <img src="https://www.svgrepo.com/show/452213/gmail.svg" alt="Gmail Icon" height="60" width="60"/>
      </a>
    </td>
    <td align="center" width="500px">
      <a href="https://wa.me/923014317809" title="Chat with me on WhatsApp">
        <img src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/master/src/images/icons/Social/whatsapp.svg" alt="WhatsApp Icon" height="60" width="60"/>
      </a>
    </td>
    <td align="center" width="500px">
      <a href="https://linkedin.com/in/shahroz-atiq" title="Connect with me on LinkedIn">
        <img src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/master/src/images/icons/Social/linked-in-alt.svg" alt="LinkedIn Icon" height="60" width="60"/>
      </a>
    </td>
    <td align="center" width="500px">
      <a href="https://instagram.com/shahahahahroz" title="Follow me on Instagram">
        <img src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/master/src/images/icons/Social/instagram.svg" alt="Instagram Icon" height="60" width="60"/>
      </a>
    </td>
  </tr>
  <tr>
    <td align="center" width="500px">
      <a href="https://www.upwork.com/freelancers/~01c437b099d917194b">Upwork</a>
    </td>
    <td align="center" width="500px">
      <a href="https://www.fiverr.com/shahrozatiq">Fiverr</a>
    </td>
    <td align="center" width="500px">
      <a href="mailto:shahrozatiq123@gmail.com">Gmail<br>shahrozatiq123@gmail.com</a>
    </td>
    <td align="center" width="500px">
      <a href="https://wa.me/923014317809">WhatsApp<br>+923014317809</a>
    </td>
    <td align="center" width="500px">
      <a href="https://linkedin.com/in/shahroz-atiq">LinkedIn</a>
    </td>
    <td align="center" width="500px">
      <a href="https://instagram.com/shahahahahroz">Instagram</a>
    </td>
  </tr>
</table>

