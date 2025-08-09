# 常见问题 (FAQ)

这里汇总了用户在使用 Go-Util 过程中最常遇到的问题和解决方案。

## 🚀 安装和配置

### Q: 如何安装 Go-Util？
```bash
# 安装核心库
go get github.com/zhoudm1743/go-util

# 独立包
go get github.com/zhoudm1743/go-util/jsonx
go get github.com/zhoudm1743/go-util/jwt
```

### Q: 支持哪些 Go 版本？
A: **Go 1.23 或更高版本**。因为我们使用了最新的泛型特性和标准库功能。

### Q: 依赖管理建议？
A: 推荐使用 Go Modules：
```bash
go mod init your-project
go get github.com/zhoudm1743/go-util@v1.4.0
```

## 🔤 字符串工具

### Q: 字符串转换失败怎么办？
```go
// 错误示例
str := util.Str("123abc")
num := str.Int()  // 返回 0，因为包含非数字字符

// 正确方式
if str.IsNumeric() {
    num := str.Int()
} else {
    // 处理非数字情况
}
```

### Q: 如何处理中文字符？
```go
str := util.Str("你好世界")
length := str.Len()           // 4 (字符数)
runeCount := str.RuneCount()  // 4 (正确的中文字符数)
```

### Q: 邮箱验证不准确？
A: 内置的 `IsEmail()` 使用基础正则表达式。对于严格验证，建议：
```go
if str.IsEmail() && additionalValidation(str.String()) {
    // 严格验证通过
}
```

## 📊 数组工具

### Q: 为什么 Filter 后数组为空？
```go
// 检查过滤条件是否正确
arr := util.Arrays(1, 2, 3, 4, 5)
result := arr.Filter(func(n int) bool {
    return n > 10  // 没有元素 > 10，所以结果为空
})

// 调试方式
arr.ForEach(func(i int, n int) bool {
    fmt.Printf("Index: %d, Value: %d\n", i, n)
    return true
})
```

### Q: 如何处理不同类型的数组？
```go
// 使用 ArrayAny 处理混合类型
mixed := util.ArrayAny(1, "hello", 3.14, true)
strings := mixed.Map(func(item interface{}) string {
    return fmt.Sprintf("%v", item)
})
```

### Q: 大数组性能问题？
A: 对于大数组（10万+元素），考虑：
- 使用并发处理
- 分批处理
- 选择合适的数据结构

```go
// 分批处理示例
arr := util.Arrays(largeData...)
chunks := arr.Chunk(1000)  // 每批1000个
```

## 🗺️ 映射工具

### Q: Map 的并发安全问题？
A: `XMap` 不是并发安全的。在多协程环境下：
```go
// 使用 sync.RWMutex 保护
var mu sync.RWMutex
m := util.NewMap[string, int]()

// 读操作
mu.RLock()
value := m.Get("key")
mu.RUnlock()

// 写操作
mu.Lock()
m.Set("key", value)
mu.Unlock()
```

### Q: 如何深度拷贝 Map？
```go
original := util.NewMap[string, interface{}]()
// ... 填充数据

// 深度拷贝
copied := util.NewMap[string, interface{}]()
original.ForEach(func(k string, v interface{}) bool {
    copied.Set(k, deepCopy(v))  // 需要实现 deepCopy
    return true
})
```

## ⏰ 时间工具

### Q: 时区处理问题？
```go
// 指定时区
beijing := util.Now().InLocation("Asia/Shanghai")
utc := util.Now().InLocation("UTC")

// 时区转换
localTime := utc.ToLocal()
```

### Q: 格式化不符合预期？
```go
// 自定义格式
now := util.Now()
custom := now.Format("2006年01月02日 15:04:05")

// 预定义格式
dateTime := now.FormatDateTime()  // 2024-01-15 14:30:45
chinese := now.FormatChinese()    // 2024年1月15日 14时30分45秒
```

## 🚀 JSONx 包

### Q: JSON 解析失败？
```go
j := jsonx.Parse(jsonString)
if j.Error() != nil {
    fmt.Printf("解析错误: %v", j.Error())
    // 检查 JSON 格式是否正确
}
```

### Q: 深度路径不工作？
```go
// 确保路径格式正确
j.Set("user.profile.name", "张三")         // ✅ 正确
j.Set("user[0].profile.name", "张三")       // ❌ 错误，不支持方括号
j.Set("user.0.profile.name", "张三")        // ✅ 正确的数组索引

// 检查路径是否存在
if !j.Has("user.profile") {
    j.Set("user.profile", map[string]interface{}{})
}
```

### Q: 性能优化建议？
```go
// 1. 复用对象
j := jsonx.Object()
for i := 0; i < 1000; i++ {
    j.Set(fmt.Sprintf("item_%d", i), i)
}

// 2. 批量操作
builder := jsonx.NewBuilder()
data := map[string]interface{}{
    "key1": "value1",
    "key2": "value2",
}
builder.AddMany(data)

// 3. 避免频繁序列化
// 在处理完成后再调用 ToJSON()
```

## 🔐 JWT 包

### Q: 签名验证失败？
```go
// 确保使用相同的密钥和算法
secret := []byte("your-secret-key")

// 生成
token, _ := jwt.GenerateHS256(secret, claims)

// 验证 - 必须使用相同的密钥
parsed, err := jwt.ParseHS256(token, secret)
if err != nil {
    fmt.Printf("验证失败: %v", err)
}
```

### Q: Token 过期处理？
```go
claims := jwt.MapClaims{
    "sub": "user123",
    "exp": time.Now().Add(24 * time.Hour).Unix(),  // 24小时后过期
    "iat": time.Now().Unix(),                       // 签发时间
}

// 验证时会自动检查过期时间
token, err := jwt.ParseHS256(tokenString, secret)
if err != nil {
    if strings.Contains(err.Error(), "expired") {
        // 处理过期情况
        return errors.New("令牌已过期，请重新登录")
    }
}
```

### Q: RSA 密钥格式问题？
```go
// PEM 格式的 RSA 私钥
privateKeyPEM := `-----BEGIN RSA PRIVATE KEY-----
MIIEowIBAAKCAQEA...
-----END RSA PRIVATE KEY-----`

// 解析密钥
privateKey, err := jwt.ParseRSAPrivateKeyFromPEM([]byte(privateKeyPEM))
if err != nil {
    return fmt.Errorf("密钥解析失败: %w", err)
}
```

## 🔢 XEnum 系统

### Q: 枚举值冲突？
```go
// 确保枚举值唯一
Status := util.NewEnumBuilder[int]().
    Add(0, "INACTIVE", "非活跃").
    Add(1, "ACTIVE", "活跃").
    Add(1, "ENABLED", "启用").  // ❌ 错误：值 1 重复
    Build()

// 正确方式
Status := util.NewEnumBuilder[int]().
    Add(0, "INACTIVE", "非活跃").
    Add(1, "ACTIVE", "活跃").
    Add(2, "ENABLED", "启用").  // ✅ 正确
    Build()
```

### Q: GORM 集成问题？
```go
// 确保实现了正确的接口
type User struct {
    ID     uint            `gorm:"primaryKey"`
    Status *util.XEnum[int] `gorm:"type:int"`  // 数据库类型要匹配
}

// 查询时的正确方式
activeStatus, _ := UserStatus.FromName("ACTIVE")
var users []User
db.Where("status = ?", activeStatus.Value()).Find(&users)
```

## 🔧 性能和优化

### Q: 内存使用过高？
A: 常见原因和解决方案：
```go
// 1. 及时释放大对象
largeArray := util.Arrays(hugeData...)
processData(largeArray)
largeArray = nil  // 显式释放

// 2. 避免不必要的拷贝
// 不好的做法
for i := 0; i < 1000; i++ {
    newArray := existingArray.Copy()  // 每次都拷贝
}

// 好的做法
processedArray := existingArray.
    Filter(condition).
    Map(transform)  // 链式调用，减少中间拷贝
```

### Q: 性能基准测试？
```go
// 使用 Go 的基准测试
func BenchmarkArrayFilter(b *testing.B) {
    arr := util.Arrays(generateTestData(1000)...)
    
    b.ResetTimer()
    for i := 0; i < b.N; i++ {
        arr.Filter(func(n int) bool { return n%2 == 0 })
    }
}

// 运行基准测试
// go test -bench=BenchmarkArrayFilter -benchmem
```

## 🐛 故障排除

### Q: 编译错误："未定义的类型"？
A: 检查 Go 版本和导入：
```go
// 确保 Go 版本 >= 1.23
go version

// 正确的导入方式
import (
    util "github.com/zhoudm1743/go-util"
    "github.com/zhoudm1743/go-util/jsonx"
    "github.com/zhoudm1743/go-util/jwt"
)
```

### Q: 运行时 panic？
A: 常见 panic 原因：
```go
// 1. 空指针访问
var arr *util.XArray[int]
arr.Length()  // panic

// 正确方式
arr := util.Arrays(1, 2, 3)
length := arr.Length()

// 2. 类型断言失败
// 使用安全的类型检查
if j.Get("field").IsString() {
    value := j.Get("field").String()
}
```

### Q: 单元测试建议？
```go
func TestStringOperations(t *testing.T) {
    tests := []struct {
        input    string
        expected string
    }{
        {"hello_world", "HelloWorld"},
        {"test_case", "TestCase"},
    }
    
    for _, tt := range tests {
        t.Run(tt.input, func(t *testing.T) {
            result := util.Str(tt.input).Snake2BigCamel().String()
            if result != tt.expected {
                t.Errorf("expected %s, got %s", tt.expected, result)
            }
        })
    }
}
```

## 🆘 获取更多帮助

### 📚 文档资源
- [快速开始指南](Quick-Start)
- [JSONx 完整指南](JSONx-Complete-Guide)
- [JWT 完整指南](JWT-Complete-Guide)
- [XEnum 完整指南](XEnum-Complete-Guide)

### 💬 社区支持
- 🐛 [GitHub Issues](https://github.com/zhoudm1743/go-util/issues) - 报告 Bug
- 💡 [GitHub Discussions](https://github.com/zhoudm1743/go-util/discussions) - 功能建议和讨论
- 📧 邮件支持：zhoudm1743@163.com

### 🔍 问题未解决？
如果您的问题在这里没有找到答案：

1. **搜索现有 Issues**：可能已经有人遇到类似问题
2. **提供详细信息**：版本号、代码示例、错误信息
3. **最小可复现示例**：创建最简单的复现代码
4. **环境信息**：Go 版本、操作系统、依赖版本

我们会尽快回复并帮助解决问题！🚀 