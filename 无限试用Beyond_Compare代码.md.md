
```bash
# 创建sh
cat > mac-boot.sh << 'EOF'
#!/bin/bash

# 清理`Beyond Compare`配置
rm -rf /Users/liuxiang/Library/Application\ Support/Beyond\ Compare/registry.dat
EOF

# 执行
sh mac-boot.sh
```