{
  "name": "@workspace/api-server",
  "version": "0.0.0",
  "private": true,
  "type": "module",
  "scripts": {
    "dev": "export NODE_ENV=development && pnpm run build && pnpm run start",
    "build": "node ./build.mjs",
    "start": "node --enable-source-maps ./dist/index.mjs",
    "typecheck": "tsc -p tsconfig.json --noEmit"
  },
  "dependencies": {
    "@workspace/api-zod": "workspace:*",
    "@workspace/db": "workspace:*",
    "cookie-parser": "^1.4.7",
    "cors": "^2.8.6",
    "drizzle-orm": "catalog:",
    "express": "^5.2.1",
    "pino": "^9.14.0",
    "pino-http": "^10.5.0"
  },
  "devDependencies": {
    "@types/cookie-parser": "^1.4.10",
     "@types/cors": "^2.8.19",
    "@types/express": "^5.0.6",
    "@types/node": "catalog:",
    "esbuild": "0.27.3",
    "esbuild": "0.28.1",
    "esbuild-plugin-pino": "^2.3.3",
    "pino-pretty": "^13.1.3",
    "thread-stream": "3.1.0"
  }
}
# ============================================================================
# SECURITY: Minimum release age for npm packages (supply-chain attack defense)
# ============================================================================
#
# This setting requires that any npm package version must have been published
# for at least 1 day (1440 minutes) before pnpm will allow installing it.
# This is a critical defense against supply-chain attacks. In most cases,
# malicious npm releases are discovered and pulled within hours, so a 1-day
# delay provides a strong safety buffer.
#
# DO NOT DISABLE THIS SETTING. Removing or setting it to 0 is considered
# extremely dangerous and leaves the entire workspace vulnerable to supply-
# chain attacks, which have been the #1 vector for npm ecosystem compromises.
#
# If you absolutely need to install a package before the 1-day window has
# passed (e.g. an urgent security bugfix), you can add it to the
# `minimumReleaseAgeExclude` allowlist below. Only consider doing this for
# packages released by trusted organizations with an impeccable security
# posture (e.g. Replit packsges, react from Meta, typescript from Microsoft). Even then,
# remove the exclusion once the 1-day window has passed.
#
# Example:
#   minimumReleaseAgeExclude:
#     - react
#     - typescript
#
# ============================================================================
minimumReleaseAge: 1440

minimumReleaseAgeExclude:
  # Exclude @replit scoped packages from the minimum release age check.
  # These are published by Replit and trusted — the supply-chain attack vector
  # this setting guards against does not apply to our own packages.
  - '@replit/*'
  - stripe-replit-sync

packages:
  - artifacts/*
  - lib/*
  - lib/integrations/*
  - scripts

catalog:
  '@replit/vite-plugin-cartographer': ^0.5.21
  '@replit/vite-plugin-dev-banner': ^0.1.1
  '@replit/vite-plugin-runtime-error-modal': ^0.0.6
  '@tailwindcss/vite': ^4.1.14
  '@tanstack/react-query': ^5.90.21
  '@types/node': ^25.3.3
  '@types/react': ^19.2.0
  '@types/react-dom': ^19.2.0
  '@vitejs/plugin-react': ^5.0.4
  class-variance-authority: ^0.7.1
  clsx: ^2.1.1
  drizzle-orm: ^0.45.2
  framer-motion: ^12.23.24
  lucide-react: ^0.545.0
  # Must be this exact version because expo requires it
  react: 19.1.0
  # Must be this exact version because expo requires it
  react-dom: 19.1.0
  tailwind-merge: ^3.3.1
  tailwindcss: ^4.1.14
  tsx: ^4.21.0
  vite: ^7.3.2
  wouter: ^3.3.5
  zod: ^3.25.76

autoInstallPeers: false

onlyBuiltDependencies:
  - '@swc/core'
  - esbuild
  - msw
  - unrs-resolver

overrides:
  # replit uses linux-x64 only, we can exclude all other platforms
  "esbuild>@esbuild/darwin-arm64": "-"
  "esbuild>@esbuild/darwin-x64": "-"
  "esbuild>@esbuild/freebsd-arm64": "-"
  "esbuild>@esbuild/freebsd-x64": "-"
  "esbuild>@esbuild/linux-arm": "-"
  "esbuild>@esbuild/linux-arm64": "-"
  "esbuild>@esbuild/linux-ia32": "-"
  "esbuild>@esbuild/linux-loong64": "-"
  "esbuild>@esbuild/linux-mips64el": "-"
  "esbuild>@esbuild/linux-ppc64": "-"
  "esbuild>@esbuild/linux-riscv64": "-"
  "esbuild>@esbuild/linux-s390x": "-"
  "esbuild>@esbuild/netbsd-arm64": "-"
  "esbuild>@esbuild/netbsd-x64": "-"
  "esbuild>@esbuild/openbsd-arm64": "-"
  "esbuild>@esbuild/openbsd-x64": "-"
  "esbuild>@esbuild/sunos-x64": "-"
  "esbuild>@esbuild/win32-arm64": "-"
  "esbuild>@esbuild/win32-ia32": "-"
  "esbuild>@esbuild/win32-x64": "-"
  "esbuild>@esbuild/aix-ppc64": '-'
  "esbuild>@esbuild/android-arm": '-'
  "esbuild>@esbuild/android-arm64": '-'
  "esbuild>@esbuild/android-x64": '-'
  "esbuild>@esbuild/openharmony-arm64": '-'
  "lightningcss>lightningcss-android-arm64": "-"
  "lightningcss>lightningcss-darwin-arm64": "-"
  "lightningcss>lightningcss-darwin-x64": "-"
  "lightningcss>lightningcss-freebsd-x64": "-"
  "lightningcss>lightningcss-linux-arm-gnueabihf": "-"
  "lightningcss>lightningcss-linux-arm64-gnu": "-"
  "lightningcss>lightningcss-linux-arm64-musl": "-"
  "lightningcss>lightningcss-linux-x64-musl": "-"
  "lightningcss>lightningcss-win32-arm64-msvc": "-"
  "lightningcss>lightningcss-win32-x64-msvc": "-"
  "@tailwindcss/oxide>@tailwindcss/oxide-android-arm64": "-"
  "@tailwindcss/oxide>@tailwindcss/oxide-darwin-arm64": "-"
  "@tailwindcss/oxide>@tailwindcss/oxide-darwin-x64": "-"
  "@tailwindcss/oxide>@tailwindcss/oxide-freebsd-x64": "-"
  "@tailwindcss/oxide>@tailwindcss/oxide-linux-arm-gnueabihf": "-"
  "@tailwindcss/oxide>@tailwindcss/oxide-linux-arm64-gnu": "-"
  "@tailwindcss/oxide>@tailwindcss/oxide-linux-arm64-musl": "-"
  "@tailwindcss/oxide>@tailwindcss/oxide-win32-arm64-msvc": "-"
  "@tailwindcss/oxide>@tailwindcss/oxide-win32-x64-msvc": "-"
  "@tailwindcss/oxide>@tailwindcss/oxide-linux-x64-musl": "-"
   "@expo/ngrok-bin>@expo/ngrok-bin-win32-x64": "-"
  # drizzle-kit uses esbuild internally on an older version that's vulnerable, this overrides it
  "@esbuild-kit/esm-loader": "npm:tsx@^4.21.0"
  esbuild: "0.27.3"
  esbuild: "0.28.1"
  "rollup>@rollup/rollup-freebsd-arm64": "-"
  "rollup>@rollup/rollup-freebsd-x64": "-"
  "rollup>@rollup/rollup-linux-arm-gnueabihf": "-"
  "rollup>@rollup/rollup-linux-arm-musleabihf": "-"
  "rollup>@rollup/rollup-linux-arm64-gnu": "-"
  "rollup>@rollup/rollup-linux-arm64-musl": "-"
  "rollup>@rollup/rollup-linux-loong64-gnu": "-"
  "rollup>@rollup/rollup-linux-loong64-musl": "-"
  "rollup>@rollup/rollup-linux-ppc64-gnu": "-"
  "rollup>@rollup/rollup-linux-ppc64-musl": "-"
  "rollup>@rollup/rollup-linux-riscv64-gnu": "-"
  "rollup>@rollup/rollup-linux-riscv64-musl": "-"
  "rollup>@rollup/rollup-linux-s390x-gnu": "-"
  "rollup>@rollup/rollup-linux-x64-musl": "-"
  "rollup>@rollup/rollup-openbsd-x64": "-"
  "rollup>@rollup/rollup-openharmony-arm64": "-"
  "rollup>@rollup/rollup-win32-arm64-msvc": "-"
  "rollup>@rollup/rollup-win32-ia32-msvc": "-"
  "rollup>@rollup/rollup-win32-x64-gnu": "-"
  "rollup>@rollup/rollup-win32-x64-msvc": "-"
  "@expo/ngrok-bin>@expo/ngrok-bin-darwin-arm64": "-"
  "@expo/ngrok-bin>@expo/ngrok-bin-darwin-x64": "-"
  "@expo/ngrok-bin>@expo/ngrok-bin-freebsd-ia32": "-"
  "@expo/ngrok-bin>@expo/ngrok-bin-freebsd-x64": "-"
  "@expo/ngrok-bin>@expo/ngrok-bin-linux-arm64": "-"
  "@expo/ngrok-bin>@expo/ngrok-bin-linux-arm": "-"
  "@expo/ngrok-bin>@expo/ngrok-bin-linux-ia32": "-"
  "@expo/ngrok-bin>@expo/ngrok-bin-sunos-x64": "-"
  "@expo/ngrok-bin>@expo/ngrok-bin-win32-ia32": "-"
  "@expo/ngrok-bin>@expo/ngrok-bin-win32-x64": "-"
  # drizzle-kit uses esbuild internally on an older version that's vulnerable, this overrides it
  "@esbuild-kit/esm-loader": "npm:tsx@^4.21.0"
  esbuild: "0.28.1"
   "@expo/ngrok-bin>@expo/ngrok-bin-win32-x64": "-"
  # drizzle-kit uses esbuild internally on an older version that's vulnerable, this overrides it
  "@esbuild-kit/esm-loader": "npm:tsx@^4.21.0"
  esbuild: "0.27.3"
  esbuild: "0.28.1"
  import React, { createContext, useContext, useEffect, useState } from "react";

export type Language = "en" | "th";

const STORAGE_KEY = "money-tracker-language";

const translations = {
  en: {
    appName: "Money Tracker",
    nav_overview: "Overview",
    nav_ledger: "Ledger",
    personalSpace: "Personal Space",
    preferences: "Preferences",
    language: "Language",

    overview_title: "Overview",
    overview_subtitle: "A calm look at your finances.",
    currentBalance: "Current Balance",
    totalIncome: "Total Income",
    totalExpenses: "Total Expenses",
    freshStartTitle: "A fresh start",
    freshStartBody:
      "Your ledger is currently empty. Add your first income or expense to begin tracking your financial journey.",
    recentActivity: "Recent Activity",
    topExpenses: "Top Expenses",
    noExpenses: "No expenses recorded yet.",

    ledger_title: "Ledger",
    ledger_subtitle: "All your financial history in one place.",
    searchPlaceholder: "Search is not implemented via API, so this is just UI for now...",
    allTypes: "All Types",
    income: "Income",
    expense: "Expense",
    allCategories: "All Categories",
    noEntriesFound: "No entries found",
    noEntriesBody: "Try adjusting your filters or add a new transaction.",
    removeEntry: "Remove entry?",
    removeEntryBody: "This will permanently delete this {type} of {amount} for {category}. This action cannot be undone.",
    keepIt: "Keep it",
    delete: "Delete",
    entryRemoved: "Entry removed",
    entryRemovedBody: "The transaction has been deleted from your ledger.",
    error: "Error",
    deleteErrorBody: "Could not delete the transaction.",

    addEntry: "Add Entry",
    newEntry: "New Entry",
    amount: "Amount",
    category: "Category",
    date: "Date",
    note: "Note (Optional)",
    notePlaceholder: "What was this for?",
    selectOrType: "Select or type...",
    saveEntry: "Save Entry",
    saving: "Saving...",
    addedSuccessfully: "Added successfully",
    addedSuccessfullyBody: "Your ledger has been updated.",
    somethingWrong: "Something went wrong",
    saveErrorBody: "Could not save the transaction.",
    amountRequired: "Amount must be greater than 0",
    categoryRequired: "Category is required",
    dateRequired: "Date is required",

    categoryGroceries: "Groceries",
    categoryDining: "Dining",
    categoryTransport: "Transport",
    categoryHousing: "Housing",
    categoryUtilities: "Utilities",
    categoryEntertainment: "Entertainment",
    categorySalary: "Salary",
    categoryFreelance: "Freelance",
    categoryOther: "Other",

    notFoundTitle: "404 Page Not Found",
    notFoundBody: "Did you forget to add the page to the router?",
  },
  th: {
    appName: "ตัวจัดการเงิน",
    nav_overview: "ภาพรวม",
    nav_ledger: "บัญชีรายการ",
    personalSpace: "พื้นที่ส่วนตัว",
    preferences: "การตั้งค่า",
    language: "ภาษา",

    overview_title: "ภาพรวม",
    overview_subtitle: "มุมมองที่สงบต่อการเงินของคุณ",
    currentBalance: "ยอดคงเหลือปัจจุบัน",
    totalIncome: "รายรับทั้งหมด",
    totalExpenses: "รายจ่ายทั้งหมด",
    freshStartTitle: "เริ่มต้นใหม่",
    freshStartBody:
      "บัญชีของคุณยังว่างอยู่ เพิ่มรายรับหรือรายจ่ายแรกของคุณเพื่อเริ่มติดตามเส้นทางการเงิน",
    recentActivity: "กิจกรรมล่าสุด",
    topExpenses: "รายจ่ายสูงสุด",
    noExpenses: "ยังไม่มีการบันทึกรายจ่าย",

    ledger_title: "บัญชีรายการ",
    ledger_subtitle: "ประวัติการเงินทั้งหมดของคุณในที่เดียว",
    searchPlaceholder: "ยังไม่รองรับการค้นหาผ่าน API ตอนนี้เป็นเพียง UI เท่านั้น",
    allTypes: "ทุกประเภท",
    income: "รายรับ",
    expense: "รายจ่าย",
    allCategories: "ทุกหมวดหมู่",
    noEntriesFound: "ไม่พบรายการ",
    noEntriesBody: "ลองปรับตัวกรองหรือเพิ่มรายการใหม่",
    removeEntry: "ลบรายการนี้?",
    removeEntryBody: "การดำเนินการนี้จะลบ{type}จำนวน {amount} สำหรับ {category} อย่างถาวร ไม่สามารถย้อนกลับได้",
    keepIt: "เก็บไว้",
    delete: "ลบ",
    entryRemoved: "ลบรายการแล้ว",
    entryRemovedBody: "รายการนี้ถูกลบออกจากบัญชีของคุณแล้ว",
    error: "เกิดข้อผิดพลาด",
    deleteErrorBody: "ไม่สามารถลบรายการได้",

    addEntry: "เพิ่มรายการ",
    newEntry: "รายการใหม่",
    amount: "จำนวนเงิน",
    category: "หมวดหมู่",
    date: "วันที่",
    note: "หมายเหตุ (ไม่บังคับ)",
    notePlaceholder: "รายการนี้เกี่ยวกับอะไร?",
    selectOrType: "เลือกหรือพิมพ์...",
    saveEntry: "บันทึกรายการ",
    saving: "กำลังบันทึก...",
    addedSuccessfully: "เพิ่มรายการสำเร็จ",
    addedSuccessfullyBody: "บัญชีของคุณได้รับการอัปเดตแล้ว",
    somethingWrong: "เกิดข้อผิดพลาด",
    saveErrorBody: "ไม่สามารถบันทึกรายการได้",
    amountRequired: "จำนวนเงินต้องมากกว่า 0",
    categoryRequired: "กรุณาระบุหมวดหมู่",
    dateRequired: "กรุณาระบุวันที่",

    categoryGroceries: "ของชำ",
    categoryDining: "อาหาร",
    categoryTransport: "การเดินทาง",
    categoryHousing: "ที่อยู่อาศัย",
    categoryUtilities: "สาธารณูปโภค",
    categoryEntertainment: "ความบันเทิง",
    categorySalary: "เงินเดือน",
    categoryFreelance: "งานอิสระ",
    categoryOther: "อื่นๆ",

    notFoundTitle: "404 ไม่พบหน้าที่ค้นหา",
    notFoundBody: "คุณลืมเพิ่มหน้านี้ในเราเตอร์หรือไม่?",
  },
} as const;

export type TranslationKey = keyof (typeof translations)["en"];

interface LanguageContextValue {
  language: Language;
  setLanguage: (lang: Language) => void;
  t: (key: TranslationKey, vars?: Record<string, string>) => string;
}

const LanguageContext = createContext<LanguageContextValue | undefined>(undefined);

function getInitialLanguage(): Language {
  if (typeof window === "undefined") return "en";
  const stored = window.localStorage.getItem(STORAGE_KEY);
  return stored === "th" || stored === "en" ? stored : "en";
}

export function LanguageProvider({ children }: { children: React.ReactNode }) {
  const [language, setLanguageState] = useState<Language>(getInitialLanguage);

  useEffect(() => {
    window.localStorage.setItem(STORAGE_KEY, language);
    document.documentElement.lang = language;
  }, [language]);

  const setLanguage = (lang: Language) => setLanguageState(lang);

  const t = (key: TranslationKey, vars?: Record<string, string>) => {
    let text: string = translations[language][key] ?? translations.en[key] ?? key;
    if (vars) {
      for (const [k, v] of Object.entries(vars)) {
        text = text.replace(`{${k}}`, v);
      }
    }
    return text;
  };

  return (
    <LanguageContext.Provider value={{ language, setLanguage, t }}>
      {children}
    </LanguageContext.Provider>
  );
}

export function useLanguage() {
  const ctx = useContext(LanguageContext);
  if (!ctx) {
    throw new Error("useLanguage must be used within a LanguageProvider");
  }
  return ctx;
}