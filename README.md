# Expo + Tamagui + Zustand Starter

> 🚀 **The complete React Native development starter** - Ready-to-ship app template with modern tech stack + specialized Claude agents for your entire mobile development workflow.

A production-ready Expo Router app pre-configured with **Tamagui** (UI + theming), **Zustand** (state management), and **8 specialized Claude agents** to accelerate your development process.

## 🌟 Why This Starter?

- **⚡ Zero Configuration**: Everything pre-configured and working out of the box
- **🎨 Modern UI System**: Tamagui with custom themes and design tokens
- **🔄 Smart State Management**: Zustand stores with TypeScript
- **🤖 AI-Powered Workflow**: 8 specialized Claude agents for development, QA, architecture, and release
- **📱 Universal**: Works seamlessly on iOS, Android, and Web
- **🏗️ Production Ready**: TypeScript, ESLint, modern React patterns

## 📦 What's Included

### Core Tech Stack
- **Expo SDK 53** + **Expo Router 5** - Modern file-based routing
- **Tamagui 1.132.24** - Universal UI system with themes and design tokens
- **Zustand 5.0** - Lightweight state management with TypeScript
- **React 19** + **React Native 0.79** - Latest React ecosystem
- **TypeScript 5.8** - Full type safety and developer experience

### Pre-configured Features
- ✅ Custom Tamagui themes (modern/classic) via `tamagui.config.ts`
- ✅ Zustand store structure at `stores/useSettings.ts`
- ✅ Babel plugin optimization for Tamagui
- ✅ React Native Reanimated for smooth animations
- ✅ ESLint + TypeScript configuration
- ✅ Platform-specific components (iOS/Web/Android)

### 🤖 Claude Agents Workflow (.claude/agents/)
Your development accelerators - specialized AI agents for every phase:

| Agent | Purpose |
|-------|---------|
| **expo-typescript-engineer** | Expo + TypeScript development, navigation, performance |
| **mobile-qa-engineer** | Quality assurance, testing against design specs |
| **native-app-architect** | Architecture decisions, performance optimization |
| **mobile-app-release-expert** | App Store/Play Store submission workflows |
| **fullstack-react-engineer** | Component architecture, API integration |
| **security-engineer-advisor** | Security best practices, data protection |
| **technical-pm-coordinator** | Project coordination, requirements translation |
| **ux-research-strategist** | User experience research and optimization |

## 🚀 Quick Start

### Option A: Use This Template (Recommended)
1. **Click "Use this template"** on GitHub to create your new repo
2. **Clone your new repo** locally
3. **Navigate to your project**:
   ```bash
   cd your-project-name
   cd my-app  # Enter the app directory
   npm install
   ```
4. **Update app configuration**:
   ```bash
   # Edit my-app/app.json
   "name": "Your App Name"
   "slug": "your-app-slug"
   ```
5. **Start development**:
   ```bash
   npx expo start
   # Press 'i' for iOS simulator
   # Press 'w' for web
   # Press 'a' for Android emulator
   ```

### Option B: Clone and Customize
```bash
git clone https://github.com/neilzhu2/expo-tamagui-zustand-starter.git
cd expo-tamagui-zustand-starter
cd my-app
npm install
npx expo start
```

### 🔧 Development Tips
```bash
# Clear cache if you modify Tamagui/Babel config
npx expo start -c

# Check Tamagui configuration
npx @tamagui/cli check

# Run linting
npm run lint
```

## 💡 Usage Examples

### Tamagui Components
```tsx
import { View, Text, Button, YStack, XStack } from 'tamagui'

export default function MyScreen() {
  return (
    <YStack padding="$4" space="$3">
      <Text fontSize="$6" fontWeight="$6">Welcome</Text>
      <XStack space="$2">
        <Button theme="modern" onPress={() => {}}>
          Modern Theme
        </Button>
        <Button theme="classic" onPress={() => {}}>
          Classic Theme
        </Button>
      </XStack>
    </YStack>
  )
}
```

### Zustand State Management
```tsx
// stores/useAppStore.ts
import { create } from 'zustand'

interface AppState {
  user: string | null
  setUser: (user: string) => void
}

export const useAppStore = create<AppState>((set) => ({
  user: null,
  setUser: (user) => set({ user }),
}))

// In your component
import { useAppStore } from '../stores/useAppStore'

const { user, setUser } = useAppStore()
```

## ⚙️ Environment Setup

### Prerequisites
- **Node.js** LTS (18+, 20 recommended)
- **Xcode** (for iOS Simulator)
- **Android Studio** (for Android development)

### Optional (for native builds):
```bash
sudo gem install cocoapods  # iOS native dependencies
```

## 🛠️ Troubleshooting

### Common Issues

**Black screen in simulator (stale Expo Go)**:
```bash
xcrun simctl uninstall booted host.exp.Exponent || true
npx expo start -c
```

**Babel/plugin errors after configuration changes**:
```bash
npx expo start -c  # Clear cache and restart
```

**Metro can't find modules**:
```bash
cd my-app  # Ensure you're in the app directory
npm install  # Reinstall dependencies
```

**Tamagui configuration issues**:
```bash
npx @tamagui/cli check  # Verify Tamagui setup
```

### 🤖 Using Claude Agents

This template includes specialized Claude agents. In Claude Code:
```bash
# Example: Get architecture guidance
@native-app-architect "Help me design the data layer for a social media app"

# Example: QA your implementation
@mobile-qa-engineer "Test my login screen against the design specs"

# Example: Prepare for app store
@mobile-app-release-expert "Guide me through iOS App Store submission"
```

## 📁 Project Structure

```
expo-tamagui-zustand-starter/
├── .claude/agents/          # 8 specialized AI agents
├── my-app/                  # Your Expo application
│   ├── app/                 # Expo Router pages
│   ├── components/          # Reusable UI components
│   ├── stores/              # Zustand state management
│   ├── constants/           # App constants and themes
│   ├── assets/              # Images, fonts, etc.
│   ├── tamagui.config.ts    # UI system configuration
│   └── package.json         # Dependencies
└── README.md               # This file
```

## 📝 Notes

- **Git-friendly**: Only source code is tracked, generated files are ignored
- **Universal**: Runs on iOS, Android, and Web with the same codebase
- **Production-ready**: Optimized Babel config, TypeScript, ESLint
- **Scalable**: Architecture patterns for larger applications

## 🚀 Ready to Ship

This starter gives you everything needed to build and ship a professional React Native app. The included Claude agents will guide you through development, testing, and deployment.

**Happy building!** 🎉

---

💡 **Tip**: The Claude agents can also help you customize this template further - just ask them to add features, modify configurations, or guide you through complex implementations.
