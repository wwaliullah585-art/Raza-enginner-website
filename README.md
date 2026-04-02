# 🤖 Kondee AI Chatbot - Complete Setup Guide

## 📌 Overview

**Kondee AI** is a lightweight, intelligent chatbot that automatically answers questions about your website content. It's designed to be:
- ✅ **Beginner-friendly** - Simple to integrate and customize
- ✅ **Lightweight** - No heavy frameworks or dependencies
- ✅ **Privacy-focused** - Everything runs locally in the browser
- ✅ **Beautiful** - Modern ChatGPT-style UI with smooth animations
- ✅ **Fast** - Instant responses without external APIs

---

## 📁 Files Created

| File | Purpose |
|------|---------|
| **chatbot.js** | Main chatbot logic and functionality |
| **chatbot-data.js** | Website content database (knowledge base) |
| **chatbot.css** | Modern styling and animations |
| **INTEGRATION_GUIDE.html** | Detailed integration instructions |
| **CHATBOT_DEMO.html** | Demo page showing chatbot in action |
| **README.md** | This file |

---

## ⚡ Quick Start (30 seconds)

### Step 1: Add Script Tags to Your HTML
Add these lines **before the closing `</head>` tag** on every page:

```html
<!-- Kondee AI Chatbot -->
<link rel="stylesheet" href="chatbot.css">
<script src="chatbot-data.js"></script>
<script src="chatbot.js"></script>
```

### Step 2: That's It! 🎉
The chatbot will appear automatically in the bottom-right corner of your page.

---

## 📋 Full Integration Steps

### 1. Upload Files
Place these 3 files in your website root directory (same folder as your HTML pages):
- `chatbot.js`
- `chatbot-data.js`
- `chatbot.css`

### 2. Add to Every Page
In each HTML file (index.html, about.html, services.html, etc.), add:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Your Page</title>
    
    <!-- Your existing CSS -->
    <link rel="stylesheet" href="style.css">
    
    <!-- Font Awesome (needed for icons) -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <!-- 🤖 KONDEE AI CHATBOT - ADD THESE 3 LINES 🤖 -->
    <link rel="stylesheet" href="chatbot.css">
    <script src="chatbot-data.js"></script>
    <script src="chatbot.js"></script>
    <!-- 🤖 END CHATBOT 🤖 -->
</head>
<body>
    <!-- Your page content -->
</body>
</html>
```

### 3. Test
Open your page in a browser and click the floating 🤖 button in the bottom-right corner.

---

## 🎨 Customization

### Change Website Content
Edit `chatbot-data.js` and update the `websiteData` object:

```javascript
const websiteData = {
  home: {
    title: "Home",
    keywords: ["home", "welcome", "start"],
    content: "Your home page content here..."
  },
  
  about: {
    title: "About",
    keywords: ["about", "who are you"],
    content: "Information about your company..."
  },
  
  // Add more sections...
};
```

### Add More Keywords
In `keywordMap`, add words that trigger each section:

```javascript
const keywordMap = {
  "data science": ["datascience"],
  "machine learning": ["datascience"],
  "python": ["datascience"],
  "contact us": ["contact"],
  "email": ["contact"],
  // Add more keywords...
};
```

### Change Colors
Edit the CSS variables in `chatbot.css`:

```css
#kondee-chatbot {
  --primary-color: #3498db;      /* Main color */
  --secondary-color: #2c3e50;    /* Text color */
  --accent-color: #e74c3c;       /* Alert color */
}
```

### Adjust Size & Position
In `chatbot.css`, modify the `.chatbot-button` and `.chat-window` classes:

```css
.chatbot-button {
  bottom: 30px;    /* Distance from bottom */
  right: 30px;     /* Distance from right */
  width: 60px;     /* Button size */
  height: 60px;
}

.chat-window {
  width: 420px;    /* Chat window width */
  height: 600px;   /* Chat window height */
  bottom: 100px;   /* Distance from bottom */
  right: 30px;     /* Distance from right */
}
```

---

## 🌟 Features Explained

| Feature | How It Works |
|---------|-------------|
| **Floating Button** | Always visible in bottom-right corner, click to open chat |
| **Chat Window** | Modern UI with messages, typing indicator, and timestamps |
| **Keyword Matching** | Analyzes user questions and finds relevant website content |
| **Typing Animation** | Shows "..." while processing for natural conversation feel |
| **Chat History** | Saves conversations in browser localStorage |
| **Mobile Responsive** | Works perfectly on phones, tablets, and desktop |
| **Dark Mode** | Automatically adapts to system preferences |
| **No Dependencies** | Works offline, no external APIs needed |

---

## 🔧 Advanced Features

### Control Chatbot with JavaScript

```javascript
// Toggle chat window
window.kondeeAI.toggleChatWindow();

// Send a message programmatically
window.kondeeAI.sendMessage("What courses do you offer?");

// Clear chat history
window.kondeeAI.clearChatHistory();

// Add a message manually
window.kondeeAI.addMessageToChat("Hello from JavaScript!", "bot");
```

### Disable Chat History
Comment out these lines in `chatbot.js`:

```javascript
// this.saveChatHistory();
// this.loadChatHistory();
```

### Customize Response Delay
In `chatbot.js`, find `sendMessage()` function:

```javascript
setTimeout(() => {
  const botResponse = this.generateBotResponse(userMessage);
  this.removeTypingIndicator();
  this.addMessageToChat(botResponse, 'bot');
  this.saveChatHistory();
}, 600 + Math.random() * 400);  // Change these numbers
```

---

## ❓ FAQ

**Q: Does the chatbot need internet?**
A: the website needs to be hosted online. The chatbot itself runs entirely in the browser without external APIs.

**Q: Can I integrate with ChatGPT or Google AI?**
A: Yes! Replace the `generateBotResponse()` function in `chatbot.js` with API calls to OpenAI, Google, etc.

**Q: Is my data private?**
A: Yes! All conversations are stored locally in your browser. Nothing is sent to external servers.

**Q: Can I change the chatbot appearance?**
A: Absolutely! All styling is in `chatbot.css`. Edit colors, size, fonts, and animations as needed.

**Q: How do I add more courses/content?**
A: Edit `chatbot-data.js` and add new sections to `websiteData` with corresponding keywords in `keywordMap`.

**Q: The chatbot isn't showing. What's wrong?**
A: Common issues:
- File paths might be incorrect (check relative paths)
- Font Awesome might not be loaded (needed for icons)
- Check browser console (F12) for JavaScript errors
- Clear browser cache and reload

**Q: Can I customize the button icon?**
A: Yes! In `chatbot.js`, change the icon in the chatbot button HTML:
```html
<i class="fas fa-comments"></i>  <!-- Change to any Font Awesome icon -->
```

**Q: Does it work on mobile?**
A: Yes! The chatbot is fully responsive and works great on mobile devices.

**Q: Can I track user interactions?**
A: Yes! Add Google Analytics events inside `chatbot.js` to track messages.

---

## 📊 Website Content Structure

Update these sections in `chatbot-data.js` with YOUR actual content:

### Home Page
```javascript
home: {
  content: "Welcome message and overview"
}
```

### About Page
```javascript
about: {
  content: "Company information, mission, team details"
}
```

### Services/Courses
```javascript
services: {
  content: "List of courses and what's offered"
}
```

### Data Science Course
```javascript
datascience: {
  content: "Curriculum, duration, what students learn"
}
```

### Data Analyst Course
```javascript
dataanalyst: {
  content: "Skills taught, prerequisites, outcomes"
}
```

### Contact Information
```javascript
contact: {
  content: "Email, phone, contact form link, support info"
}
```

---

## 🚀 Next Steps

1. **Update Content** - Edit `chatbot-data.js` with your actual website information
2. **Test Thoroughly** - Ask various questions to ensure good responses
3. **Customize Colors** - Match your brand colors in `chatbot.css`
4. **Monitor Usage** - Add analytics to track chatbot interactions
5. **Improve Keywords** - Add more keywords as you learn what users ask about
6. **Deploy** - Upload files to your web server
7. **Gather Feedback** - Monitor which questions users ask often

---

## 🐛 Troubleshooting

| Problem | Solution |
|---------|----------|
| Button not appearing | Check that `chatbot.css` file path is correct; verify Font Awesome is loaded |
| Button not clickable | Check browser console for JavaScript errors; ensure `chatbot.js` loaded |
| Wrong responses | Update keywords in `keywordMap` to better match user questions |
| Styling looks wrong | Check for CSS conflicts with other stylesheets; check z-index values |
| Chat history not saving | Works in normal mode, but not in incognito/private browsing |
| Icons not showing | Ensure Font Awesome CDN link is present in your HTML |

---

## 📚 Files Reference

### chatbot.js - Key Functions
```javascript
// Main class
class KondeeAIChatbot { }

// Key methods:
toggleChatWindow()           // Show/hide chat
sendMessage(message)         // Send user message
generateBotResponse(question) // Get AI response
addMessageToChat(msg, type)  // Add message to display
clearChatHistory()           // Reset conversation
```

### chatbot-data.js - Structure
```javascript
const websiteData = { }       // Content database
const keywordMap = { }        // Keyword to content mapping
function findMatchingContent(question) { }  // Search logic
function generateResponse(question) { }     // Response generator
```

### chatbot.css - Main Classes
```css
#kondee-chatbot              /* Main container */
.chatbot-button              /* Floating button */
.chat-window                 /* Chat window */
.message.user-message        /* User message bubble */
.message.bot-message         /* Bot message bubble */
.typing-animation            /* Typing indicator */
```

---

## 🎯 Best Practices

✅ **DO:**
- Update website content regularly in `chatbot-data.js`
- Keep keywords simple and clear
- Test on multiple devices (desktop, tablet, mobile)
- Monitor frequently asked questions and improve responses
- Add analytics to track usage

❌ **DON'T:**
- Put sensitive information in the chatbot content
- Use very long responses (keep it brief and helpful)
- Forget to add Font Awesome CDN link
- Mix relative and absolute file paths
- Load the same script multiple times

---

## 🔐 Security & Privacy

- ✅ No data is sent to external servers
- ✅ Chat history stored locally in browser only
- ✅ No login or authentication required
- ✅ No cookies or tracking (unless you add it)
- ✅ GDPR compliant (no user data collected)

---

## 📞 Support

If you encounter issues:
1. Check the **INTEGRATION_GUIDE.html** for detailed instructions
2. Open **CHATBOT_DEMO.html** to see a working example
3. Check browser console (F12) for error messages
4. Verify all file paths are correct
5. Clear browser cache and reload

---

## 🎁 Bonus: Feature Ideas

Consider adding these features in the future:
- Lead capture form in chatbot
- Integration with email service (Mailchimp, Convertkit)
- Real AI integration (OpenAI, Google Vertex AI)
- Analytics dashboard
- Multi-language support
- Voice input/output
- Integration with CRM system
- Chat rating system
- Admin dashboard to manage responses

---

## 📝 Changelog

### Version 1.0 (Current)
- Initial release
- Floating chat button
- Smart keyword matching
- Chat history
- Mobile responsive
- Modern UI with animations
- No external dependencies

---

## 📄 License

Free to use and modify for your website. No attribution required.

---

## 🎉 You're All Set!

Your Kondee AI chatbot is ready to use. Simply:

1. ✅ Copy the 3 files to your server
2. ✅ Add script tags to each page
3. ✅ Update `chatbot-data.js` with your content
4. ✅ Test and deploy!

**Questions?** Check **INTEGRATION_GUIDE.html** for detailed instructions and FAQs.

**Want to see it in action?** Open **CHATBOT_DEMO.html** in your browser.

---

Happy chatting! 🚀
