# 🚀 VideoScriptAI: Transform Ideas into Captivating Video Scripts

![VideoScriptAI Logo](logo.png)

## 🎥 **Your AI-Powered Video Script Assistant**

VideoScriptAI is a cutting-edge AI-powered application designed to revolutionize the way content creators, marketers, and filmmakers bring their ideas to life. From explainer videos to social media content, VideoScriptAI makes it effortless to generate professional, engaging, and ready-to-use video scripts – all in a matter of minutes.

---

## 🌟 **Why Choose VideoScriptAI?**

Whether you're a professional filmmaker or a content creator navigating the world of video production, VideoScriptAI is here to simplify your workflow. With powerful AI at its core, this tool offers:

- **🚀 Fast and Intelligent Script Generation:** Turn ideas into polished video scripts based on simple prompts or topics.
- **📋 Multiple Video Formats:** Create scripts tailored for explainer videos, tutorials, advertisements, or social media content.
- **🎨 Customizable Templates:** Choose from pre-built templates or design your own to suit your unique style.
- **🖋️ Intuitive Editing Tools:** Fine-tune generated scripts with an easy-to-use editor.
- **🌍 Multilingual Support:** Generate scripts in multiple languages to reach a global audience.
- **📂 Flexible Export Options:** Download scripts in TXT, PDF, or Word formats.
- **🌐 Web-Based Access:** Accessible from any modern browser with a sleek, user-friendly design.

---

## 📋 **Features at a Glance**

| **Feature**                    | **Description**                                                                 |
|--------------------------------|---------------------------------------------------------------------------------|
| **AI-Powered Script Creation** | Generate high-quality scripts based on minimal input.                           |
| **Custom Templates**           | Import or create custom script templates to fit any style or format.            |
| **Editing Tools**              | Refine your generated scripts with a built-in editor.                          |
| **Multilingual Output**        | Write scripts in multiple languages for global audiences.                      |
| **Web-Based Access**           | No installation required – access the interface via any modern web browser.    |
| **Export Options**             | Save and share your scripts in TXT, PDF, or Word formats.                      |
| **Scalable Usage**             | Perfect for individual creators, teams, and enterprises alike.                 |

---

## 🛠️ **Technology Stack**

- **Backend:** C# (.NET 8)
- **Frontend:** HTML, CSS, JavaScript
- **AI Integration:** OpenAI GPT API (or other AI services)
- **Testing Framework:** xUnit

---

## 🚀 **Getting Started**

### Prerequisites
- .NET 8 SDK
- Visual Studio 2022 (recommended) or any IDE supporting C#
- Access to a SQL Server database
- Gemini API key to use AI script generation

### Installation Steps
1. **Clone the Repository**  
   ```bash
   git clone https://github.com/rimpx/videoScriptAI.git
   cd videoScriptAI
   ```

2. **Restore Dependencies**  
   ```bash
   dotnet restore
   ```

3. **Configure local secrets**
   The database connection string is required. Add it and the Gemini API key to .NET User Secrets (values are stored outside the repository):
   ```bash
   dotnet user-secrets set "ConnectionStrings:DefaultConnection" "<SQL_SERVER_CONNECTION_STRING>"
   dotnet user-secrets set "ApiKeys:Gemini" "<GEMINI_API_KEY>"
   ```
   Google sign-in is optional; if needed, configure its client ID and secret the same way:
   ```bash
   dotnet user-secrets set "Authentication:Google:ClientId" "<GOOGLE_CLIENT_ID>"
   dotnet user-secrets set "Authentication:Google:ClientSecret" "<GOOGLE_CLIENT_SECRET>"
   ```

4. **Build and Run**  
   ```bash
   dotnet run --project videoscriptAI.csproj
   ```

5. **Access the Application**  
   Open `http://localhost:5174` (or `https://localhost:7077`). These URLs come from the `videoscriptAI` launch profile.

---

## ⚙️ **Configuration**

Store local credentials using .NET User Secrets rather than committing them to `appsettings.json`:

```bash
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "<SQL_SERVER_CONNECTION_STRING>"
dotnet user-secrets set "ApiKeys:Gemini" "<GEMINI_API_KEY>"
```



---

## 📊 **Usage Examples**

### Basic Script Generation
1. Open the web interface.
2. Choose a script template (e.g., "YouTube Tutorial").
3. Enter your topic and key points.
4. Click **"Generate Script"**.
5. Review, edit, and export your script.

### Advanced Customization
1. Navigate to the `Templates` directory.
2. Add custom template files following the existing format.
3. Restart the application to load new templates.
4. Use your custom templates for future script generation.

---

## 👥 **Contributing**

We welcome contributions to make VideoScriptAI even better! Here's how you can contribute:

1. **Fork the Repository**  
   Click on the "Fork" button on this repository.

2. **Create a Feature Branch**  
   ```bash
   git checkout -b feature/amazing-feature
   ```

3. **Commit Your Changes**  
   ```bash
   git commit -m 'Add an amazing feature'
   ```

4. **Push to Your Branch**  
   ```bash
   git push origin feature/amazing-feature
   ```

5. **Open a Pull Request**  
   Submit your changes for review.



---

## 📬 **Contact**

For inquiries or support, feel free to reach out:

- **GitHub Profile:** [Rimpx](https://github.com/rimpx)  
- **Repository Link:** [VideoScriptAI](https://github.com/rimpx/videoScriptAI)

---

**VideoScriptAI** – *Empowering Creators to Craft Captivating Stories*
Project Link: [https://github.com/rimpx/videoScriptAI](https://github.com/rimpx/videoScriptAI)

## 🙏 Acknowledgements

- [.NET Community](https://dotnet.microsoft.com/) for the development framework
- All contributors who have helped shape this project
