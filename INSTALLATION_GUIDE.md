# 🎉 ZombieCoder Workstation - Installation & Setup Guide

## 🚀 Quick Start

### 1. System Requirements
- **Node.js**: 18.0.0 or higher
- **npm**: 9.0.0 or higher
- **VS Code**: 1.85.0 or higher
- **Memory**: 8GB RAM minimum
- **Storage**: 10GB free space

### 2. Installation Commands

```bash
# Clone the repository
git clone https://github.com/zombiecoder/workstation.git
cd workstation

# Install main server dependencies
npm install

# Set up environment
cp .env.example .env
# Edit .env with your settings

# Initialize database
npm run db:push

# Start the main server
npm run dev
```

### 3. VS Code Extension Setup

```bash
# Navigate to extension directory
cd vscode-extension

# Install dependencies
npm install

# Compile the extension
npm run compile

# Package the extension
npm run package

# Install in VS Code
# 1. Open VS Code
# 2. Go to Extensions (Ctrl+Shift+X)
# 3. Click "..." menu
# 4. Select "Install from VSIX..."
# 5. Choose zombiecoder-workstation.vsix
```

### 4. Proxy Server Setup

```bash
# Navigate to proxy server
cd mini-services/proxy-server

# Install dependencies
npm install

# Start the proxy server
npm run dev
```

## 🔧 Configuration

### Environment Variables (.env)

```env
# Main Server
NODE_ENV=development
PORT=3000
DATABASE_URL="file:./db/custom.db"

# Z.ai SDK
Z_AI_API_KEY=your-z-ai-api-key

# Security
NEXTAUTH_SECRET=your-nextauth-secret
NEXTAUTH_URL=http://localhost:3000

# Proxy Server
PROXY_SERVER_URL=http://localhost:3031
MAIN_SERVER_URL=http://localhost:3000
```

### VS Code Extension Settings

```json
{
  "zombiecoder.serverUrl": "http://localhost:3000",
  "zombiecoder.apiKey": "",
  "zombiecoder.defaultAgent": "general",
  "zombiecoder.autoSave": true,
  "zombiecoder.maxTokens": 2000,
  "zombiecoder.temperature": 0.7,
  "zombiecoder.enableStreaming": true,
  "zombiecoder.showLineNumbers": true
}
```

## 🌐 Access Points

### Main Application
- **URL**: http://localhost:3000
- **Admin Panel**: http://localhost:3000/admin
- **API**: http://localhost:3000/api/agent

### VS Code Extension
- **Commands**: Ctrl+Shift+Z (Ask Agent)
- **Chat Panel**: View → Open View → ZombieCoder
- **Settings**: Preferences → ZombieCoder

### Proxy Server
- **URL**: http://localhost:3031
- **Health Check**: http://localhost:3031/health
- **Metrics**: http://localhost:3031/metrics

## 🧪 Testing

### Test the System

```bash
# Test main server
curl http://localhost:3000/api/agent?action=health

# Test proxy server
curl http://localhost:3031/health

# Test VS Code extension
# 1. Open VS Code
# 2. Use Ctrl+Shift+Z
# 3. Enter a test question
# 4. Verify response
```

### Expected Results

```json
// Health check response
{
  "success": true,
  "data": {
    "masterAgent": true,
    "intentClassifier": true,
    "agents": {
      "code-assistant-001": true,
      "virtual-teacher-001": true,
      "analysis-agent-001": true,
      "general-assistant-001": true
    },
    "uptime": 3600
  }
}
```

## 🔍 Verification Checklist

### ✅ Main Server
- [ ] Server starts without errors
- [ ] Database connection successful
- [ ] Master Agent initializes
- [ ] Health check returns positive
- [ ] API endpoints respond correctly

### ✅ VS Code Extension
- [ ] Extension compiles successfully
- [ ] Extension installs in VS Code
- [ ] Commands appear in command palette
- [ ] Chat panel opens correctly
- [ ] Agent requests work properly

### ✅ Proxy Server
- [ ] Proxy server starts without errors
- [ ] Health check returns positive
- [ ] Requests are proxied correctly
- [ ] Metadata headers are added
- [ ] Logging works properly

### ✅ Integration
- [ ] VS Code extension connects to main server
- [ ] Admin panel shows extension status
- [ ] Agent requests are processed correctly
- [ ] Responses are streamed properly
- [ ] All components work together

## 🚨 Troubleshooting

### Common Issues

#### Server Won't Start
```bash
# Check Node.js version
node --version  # Should be 18+

# Check port availability
netstat -tulpn | grep :3000

# Check logs
npm run dev 2>&1 | tee dev.log
```

#### Extension Not Loading
```bash
# Check VS Code version
code --version  # Should be 1.85+

# Check extension logs
# Open VS Code
# Help -> Toggle Developer Tools
# Check Console for errors

# Reinstall extension
code --uninstall-extension zombiecoder.zombiecoder-workstation
code --install-extension zombiecoder-workstation.vsix
```

#### Connection Issues
```bash
# Test server connectivity
curl http://localhost:3000/api/agent?action=health

# Test proxy server
curl http://localhost:3031/health

# Check firewall
sudo ufw status
sudo ufw allow 3000
sudo ufw allow 3031
```

## 📚 Documentation

- **Complete Documentation**: [COMPLETE_DOCUMENTATION.md](./COMPLETE_DOCUMENTATION.md)
- **API Reference**: [API Documentation](./docs/api.md)
- **VS Code Extension Guide**: [Extension Guide](./docs/extension.md)
- **Admin Panel Guide**: [Admin Guide](./docs/admin.md)

## 🤝 Support

- **Issues**: [GitHub Issues](https://github.com/zombiecoder/workstation/issues)
- **Discussions**: [GitHub Discussions](https://github.com/zombiecoder/workstation/discussions)
- **Community**: [Discord Server](https://discord.gg/zombiecoder)

## 🎯 Next Steps

1. **Explore Features**: Try different agent types and commands
2. **Customize Settings**: Adjust configuration to your needs
3. **Monitor Performance**: Use admin panel to track usage
4. **Extend Functionality**: Add custom agents or integrations
5. **Contribute**: Submit pull requests for improvements

---

**🎉 Congratulations! You have successfully installed ZombieCoder Workstation!**

The system is now ready to use with:
- ✅ Master Agent System
- ✅ VS Code Extension
- ✅ Admin Panel
- ✅ Proxy Server
- ✅ Complete Documentation

Enjoy your AI-powered development experience! 🚀