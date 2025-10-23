## 💻 安装使用

- 安装依赖
```bash
pnpm install @sjw/stylelint stylelint -w
```

- 配置文件
根目录创建`stylelint.config.mjs`文件：
```ts
export default {
  extends: ['@sjw/stylelint'],
  root: true,
};
```
