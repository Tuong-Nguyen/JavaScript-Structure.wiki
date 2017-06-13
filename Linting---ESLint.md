Enforce coding standard

1. Config file: .eslintrc.json
1. Define Rules
1. Define Warning vs. Errors
1. Plugins for frameworks: React - Angular, ...
1. Preset: an pre-defined rules  

ESLint Recommended

## Install

```cmd
npm install eslint --save-dev
```

Add .eslintrc.json file

```json
{
  "parserOptions": {
    "ecmaVersion": 6
  },
  "rules": {
    "semi": 2
  }
}
```

## Configure ESLint in webstorm

Ctrl+Alt+S > ESLint  
Enable  
Set configuration file  

Webstorm will report warning/errors in code where violates eslint rules.
