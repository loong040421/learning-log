# 学习日志 · 从零到 GitHub 作品集

> 起点：2026-12-13（Day 0）。每天学什么、做了什么、踩了什么坑，都记在这里。
> 配套项目：[workday-radar](https://github.com/loong040421/workday-radar) ·
> [tiny-chess-01-bot](https://github.com/loong040421/tiny-chess-01-bot)
> 📄 **Word 版**：`学习日志.docx`（和这份文件同步更新，方便打印和离线看）
> 当前进度：**Day 0–7 已完成**，P1（workday-radar）与 P2（dupefinder）均完成；下一个：Day 8 · P3 gitstat

## 目录

- [Day 0 · 第一次提交](#day-0--第一次提交)
- [Day 1 · 网页三件套](#day-1--网页三件套)
- [Day 2 · 让页面算起来](#day-2--让页面算起来)
- [Day 3 · 发布上线](#day-3--发布上线)
- [Day 4 · 第二个项目：命令行工具 dupefinder](#day-4--第二个项目命令行工具-dupefinder)
- [Day 5 · 按文件内容找重复](#day-5--按文件内容找重复)
- [Day 6 · 让它敢删文件](#day-6--让它敢删文件)
- [Day 7 · 自动测试、README 与截图](#day-7--自动测试readme-与截图)
- [附录 A · 每天的工作循环](#附录-a--每天的工作循环)
- [附录 B · 术语表](#附录-b--术语表)
- [附录 C · 口试题与答案](#附录-c--口试题与答案)

---

## Day 0 · 第一次提交

**日期**：2026-12-13

**学到的概念**

| 概念 | 一句话 |
|---|---|
| 工作区 | 你电脑上那个文件夹里的文件 |
| commit | 给此刻的文件夹拍一张快照，并写一句话说明改了什么 |
| push | 把快照上传到 GitHub |
| clone | 把 GitHub 上的仓库复制一份到你电脑上 |

**动手**：装 GitHub Desktop → 登录 → 新建仓库 `workday-radar`（README + MIT）→ clone → 改 README → commit → push。

**坑**：GitHub Desktop 会自动在 Summary 框里填「Update README.md」，**不改它就会进历史**。规则：动词开头，说清做了什么。

**口试**：克隆和推送的方向？→ clone 是 GitHub → 本地；push 是本地 → GitHub。
忘了 commit 或忘了 push，GitHub 网页上能看到改动吗？→ 都不能，必须 commit + push 两步都做完。

---

## Day 1 · 网页三件套

**日期**：2026-12-14

**学到的概念**

- 一个网页 = 三个文件分工：`index.html`（有什么）、`style.css`（长什么样）、`app.js`（点了之后发生什么）
- `id="xxx"`：给元素起名字，JS 靠 `document.getElementById('xxx')` 找到它
- `<input type="date">`：让浏览器弹日历
- **`<script src="app.js"></script>` 必须放在 `</body>` 前面**：浏览器从上往下读，放在 `<head>` 里执行时下面的元素还没被创建，`getElementById` 返回 `null`，再调用 `addEventListener` 就报错
- `addEventListener('click', 函数)`：挂一个「点击时执行」的监听
- `textContent`：改元素里的文字

**动手**：写出 `index.html`、`style.css`、`app.js`，点按钮显示「你选了：开始 到 结束」。

**坑**：三个文件建好了但**没 commit**，远程仓库还是只有 README 和 LICENSE。
教训：GitHub Desktop 左侧的 Changes 显示几行，就是你还未提交文件的个数——它是空的，说明文件不在这个仓库里。

**口试**：`getElementById('result')` 的 `'result'` 对应 HTML 里的 `id="result"`。
把 `id="calc"` 改成 `id="go"` 而 JS 不改 → 按钮没反应（`getElementById('calc')` 返回 `null`）。

---

## Day 2 · 让页面算起来

**日期**：2026-12-15

**学到的概念**

- `for (let d = s; d <= e; d.setDate(d.getDate() + 1))`：从开始一天一天走到结束
- `Date` 对象、`getDay()`（0=周日，6=周六）、`setDate()`（跳到下一天，跨月自动进位）
- `===` / `!==` 比较相等，`||` 表示「或者」
- **`return`：立刻结束当前函数**，后面的代码一律不执行
- 输入校验（两道「安检门」）：空日期、开始晚于结束

**代码骨架**

```js
calc.addEventListener('click', () => {
  if (start.value === '' || end.value === '') {
    result.textContent = '请先把两个日期都选上';
    return;
  }
  const s = new Date(start.value);
  const e = new Date(end.value);
  if (s > e) {
    result.textContent = '开始日期不能晚于结束日期';
    return;
  }
  let days = 0, workdays = 0;
  for (let d = s; d <= e; d.setDate(d.getDate() + 1)) {
    days++;
    const w = d.getDay();
    if (w !== 0 && w !== 6) workdays++;
  }
  result.textContent = '共 ' + days + ' 天，其中工作日 ' + workdays + ' 天';
});
```

**踩过的坑**

| 现象 | 原因 | 记住 |
|---|---|---|
| 按钮完全没反应 | `d,setDate(...)` —— 点号写成了逗号，`setDate` 变成不存在的全局函数 | 控制台：`ReferenceError: setDate is not defined` |
| 页面一开始就坏了 | `const w = d,getDay();` —— 又写成逗号，解析阶段就失败 | 控制台：`SyntaxError: Missing initializer in const declaration` |
| 结果永远是 0 天 | TODO 只写成注释，`days++` 没真的写 | 注释是给人看的，电脑不会执行 |
| 空输入/日期倒置也显示「共 0 天」 | 没有校验，错误输入得到一个**看起来对的错答案** | 最危险的一类 bug |

**调试方法**：按 F12 → Console，再看报错。`SyntaxError` = 整个文件没加载；`ReferenceError` = 加载了但执行到那一行才爆。

**口试**：删掉 `return` 会怎样？→ 提示文字刚写上去，就被后面算出来的「共 0 天」覆盖掉，安检门白装。
把 `+ 1` 删掉会怎样？→ `d` 永远不前进，条件永远成立，死循环，页面卡死。
`s > e` 为什么能比？→ Date 对象比较时会转成毫秒时间戳再比。

---

## Day 3 · 发布上线

**日期**：2026-12-16

**学到的概念**

| 属性 / 概念 | 作用 |
|---|---|
| `background` | 背景色 |
| `padding` | 内边距（内容离边框多远） |
| `border-radius` | 圆角 |
| `box-shadow` | 阴影 |
| `:hover` | 鼠标悬停时的样子 |
| **GitHub Pages** | 把仓库里的文件当免费静态网站托管 |

**部署步骤**：仓库 → Settings → Pages → Source 选 Deploy from a branch → Branch 选 `main` / `(root)` → Save → 等 1–2 分钟。

**在线地址**：https://loong040421.github.io/workday-radar/

**踩过的坑**

1. **改本地没 push，Pages 上还是旧的**。Pages 读的是 GitHub 上 `main` 分支最后一次 push 的内容，不是你电脑。push 后还要等 1–2 分钟构建，浏览器有缓存，Ctrl+F5 强刷。
2. **README 变成两份**。改 README 时是追加，不是替换——Ctrl+A 全选删掉再粘新的。
3. **`screenshot.png.png`**。Windows 默认隐藏扩展名，你输入 `screenshot.png` 被当成名字又补了一个 `.png`。在 VS Code 里改（它显示完整文件名），改完引用也要一字不差。
4. **commit message 又留了默认**。要全选删掉灰色建议字再自己打。

**口试**：Pages 为什么等一两分钟？它读哪里的文件？→ 读的是远程 `main`，要排队构建。
`new Date('2026-12-14')` 和 `new Date(2026, 11, 14)` 的区别？→ 前者按 UTC 零点解析，东八区是 08:00；后者按本地时间 00:00。在美国（UTC-5）前者变成 12-13 19:00，`getDay()` 算成周日，工作日就少算一天。
README 里为什么写 `screenshot.png`？→ 图片引用是相对路径，必须和仓库里的文件名一字不差。

---

## Day 4 · 第二个项目：命令行工具 dupefinder

**日期**：2026-12-18

**项目是什么**：一个 Python 命令行工具——给它一个文件夹，它会扫描里面所有文件，按**内容**找出重复的文件（默认只报告、不动手）。

**学到的概念**

| 概念 | 一句话 |
|---|---|
| 终端 / 命令行 | 用文字下命令的窗口。VS Code 里按 Ctrl + 反引号打开；提示符 `PS C:\...>` 告诉你此刻在哪 |
| `dir` / `cd` | 看当前目录有什么 / 切换目录 |
| `argparse` | Python 标准库，用来处理命令行参数 |
| 位置参数 | `python dupefinder.py 文件夹` 里的「文件夹」 |
| `Path` | 路径对象；`root.rglob("*")` 递归找出它下面所有东西 |
| `path.is_file()` | 是不是普通文件（文件夹返回 False） |
| `path.stat().st_size` | 文件大小（字节） |
| `if __name__ == "__main__":` | Python 固定结尾：直接运行这个文件时才调用 `main()` |
| 缩进 | Python 用「行首空格数」判断代码属于谁：`if` 里面缩进 4 格，离开 `if` 要退回 4 格 |

**Day 4 版的代码**

```python
import argparse
from pathlib import Path


def main():
    parser = argparse.ArgumentParser(description="找出一个文件夹里的重复文件")
    parser.add_argument("folder", help="要扫描的文件夹")
    args = parser.parse_args()

    root = Path(args.folder)

    if not root.exists():
        print("文件夹不存在：", root)
        return

    count = 0
    total = 0

    for path in root.rglob("*"):
        if not path.is_file():
            continue
        count += 1
        total += path.stat().st_size

    print("扫描了", count, "个文件，共", total, "字节")


if __name__ == "__main__":
    main()
```

**跑起来**

```
cd C:\Users\long\Documents\projects\duperfinder
python dupefinder.py .
```

输出：`扫描了 38 个文件，共 34807 字节`（注意：这 38 个里大部分是 `.git` 文件夹内部的记录，Day 5 会讲怎么排除隐藏目录）。

**踩过的坑**

| 现象 | 原因 | 记住 |
|---|---|---|
| `can't open file ... No such file or directory` | 终端所在目录不对（提示符是 `C:\Users\long`，不是项目目录） | 先看提示符。`dir` 确认文件在不在；`cd` 到项目目录，或用 VS Code 自带终端 |
| 多个拼写错误：`add_aegument` / `paeser` | 函数名/变量名拼错了 | 报错里的行号就是线索 |
| 整段代码缩进 8 格 | 把 `return` 后面的代码也缩进了 `if` 里面，永远到不了 | 冒号后缩进 4 格，退出区块要往回退 |
| `"个文件，共" total` | 少了个逗号 → SyntaxError | 参数之间必须有逗号 |
| `if __name__` 被缩进在函数里 | 它必须顶格写（第 0 列） | 文件结尾的固定写法要顶格 |

**口试（自己想想，答案在附录 C）**

1. `python dupefinder.py .` 里的 `.` 是什么意思？
2. 为什么报错说 “can't open file” 时，第一反应要看提示符？
3. `if not root.exists(): … return` 之后，为什么 `count = 0` 要退回到 4 格缩进？

---

## Day 5 · 按文件内容找重复

**日期**：2026-12-19

**目标**：给一个文件夹，找出**内容相同**的文件组，并说清能省多少空间。

**学到的概念**

| 概念 | 一句话 |
|---|---|
| 字典 dict | 键 → 值 的映射。这里用「文件大小」当键、「一组路径」当值 |
| `if size not in by_size:` | 第一次见到这个键，先建一个空列表 |
| `by_size[size].append(path)` | 把这个文件放进对应的列表里 |
| `by_size.items()` | 同时取出键和值逐个遍历 |
| 哈希 / SHA-256 | 把文件内容压成固定 64 位十六进制字符串；内容一样指纹一样，改一个字节就完全不同 |
| `open(path, "rb")` | 以**二进制**方式打开（读图片、压缩包必须这样） |
| `with open(...) as f:` | 用完自动关文件 |
| `f.read(1024 * 1024)` 循环 | 每次读 1 MB，不把大文件整个塞进内存 |
| `h.update(chunk)` / `h.hexdigest()` | 一块块喂给哈希器，最后取出 64 位指纹 |
| `path.parts` | 路径的每一段；`".git" in path.parts` 用来跳过 `.git` 内部文件 |
| 列表推导式 | `[x for x in xs if 条件]` 一行筛出满足条件的项 |

**今天新增的两段代码**

```python
def file_hash(path):
    h = hashlib.sha256()
    with open(path, "rb") as f:
        while True:
            chunk = f.read(1024 * 1024)
            if not chunk:
                break
            h.update(chunk)
    return h.hexdigest()
```

```python
    # 第一步：按大小分组
    by_size = {}
    for path in root.rglob("*"):
        if not path.is_file():
            continue
        if ".git" in path.parts:
            continue
        size = path.stat().st_size
        if size not in by_size:
            by_size[size] = []
        by_size[size].append(path)

    # 第二步：大小一样的算指纹，按指纹分组
    by_hash = {}
    for size, paths in by_size.items():
        if len(paths) < 2:
            continue
        for path in paths:
            h = file_hash(path)
            if h not in by_hash:
                by_hash[h] = []
            by_hash[h].append(path)

    # 第三步：指纹相同就是重复
    dup_groups = [paths for paths in by_hash.values() if len(paths) > 1]
```

**验证（用临时文件夹 `test-dupes`）**

造了 6 个文件：`a.txt`、`b.txt`、`sub\c.txt` 内容相同；`d.txt`、`x.txt`、`y.txt` 都是 16 字节但内容不同。运行结果：

```
找到 1 组重复文件

第 1 组: 3 个副本，每个 16 字节
   C:\Users\long\Documents\projects\test-dupes\a.txt
   C:\Users\long\Documents\projects\test-dupes\b.txt
   C:\Users\long\Documents\projects\test-dupes\sub\c.txt

可删除 32 字节 (保留每组第一个)
```

- 内容相同的三个文件被归到一组（c 在子文件夹里也被找到）
- 大小一样但内容不同的 d / x / y **没被误判** → 证明指纹在起作用
- 扫描项目自己的文件夹：`没有找到重复文件`（`.git` 被跳过）

**为什么要两步（大小 → 指纹）**

- 哈希要读完整个文件，最慢。先在「大小」上筛一次：大小不同的文件**绝不可能**内容相同，90% 以上的文件不用算指纹
- 只看文件名也不行：名字不同但内容可能一样；同一个名字在不同文件夹里内容也可能不同

---

## Day 6 · 让它敢删文件

**日期**：2026-12-21

**目标**：给工具加上「真的删除」，但要用三道闸门把它关住。

**三道闸门**

1. **默认只报告**：不加 `--apply` 永远不删（`action="store_true"` 的开关参数）
2. **二次确认**：加了 `--apply` 还要在终端输入 `yes`
3. **只删多余副本**：`paths[1:]` —— 每组永远保留第一个

**学到的概念**

| 概念 | 一句话 |
|---|---|
| `action="store_true"` | 开关参数：命令里写了 `--apply` → `args.apply` 为 True；不写为 False |
| `input("提示")` | 在终端等用户打字，回车后把打的内容作为字符串返回 |
| `.strip().lower()` | 去掉首尾空格并转小写；这样 ` Yes ` 也算确认 |
| `p.unlink()` | 删除文件（**不进回收站**，删了就是删了） |
| `paths[1:]` | 切片：从第二个开始到末尾，即「除了第一个以外的所有」 |
| `path.is_symlink()` | 判断是不是符号链接（指向别的文件的捷径文件） |
| `try / except OSError as e:` | 出错时接住错误、打印一句、继续跑，不让程序崩 |
| `return None` | `file_hash` 读不了文件时返回 `None`，调用方用 `if h is None: continue` 跳过 |

**关键的几段代码**

```python
    parser.add_argument("--apply", action="store_true", help="真的删除重复文件（默认只报告）")
```

```python
    if not args.apply:
        print("\n这只是报告。要真的删除，请在命令后加 --apply")
        return

    answer = input("要删除上面这些重复文件吗？输入 yes 确认：")
    if answer.strip().lower() != "yes":
        print("已取消，没有删除任何文件")
        return

    deleted = 0
    for paths in dup_groups:
        for p in paths[1:]:
            try:
                p.unlink()
                deleted += 1
            except OSError as e:
                print("删不掉：", p, e)
    print(f"已删除 {deleted} 个文件")
```

**验证（实际跑的结果）**

- 不带 `--apply`：打印 1 组重复 + 「这只是报告。要真的删除，请在命令后加 --apply」
- `--apply` 输入 `no`：打印「已取消，没有删除任何文件」
- `--apply` 输入 `yes`：打印「已删除 2 个文件」；剩下 `a.txt`、`d.txt`、`x.txt`、`y.txt` —— a 组留下一个，大小相同但内容不同的 x/y 没被误删

**这天的坑（都是真的，记下来）**

| 现象 | 原因 | 记住 |
|---|---|---|
| 程序运行完全没输出、退出码 0 | 文件末尾少了 `if __name__ == "__main__": main()`，代码只定义了函数，没人调用 | 脚本必须有"入口" |
| 补了入口还是没反应 | 这两行被缩进到 `main()` 里面（4/8 格）→ 仍然永远不执行 | 入口要 `if` 顶格、`main()` 缩进 4 格 |
| 打印「没有找到重复文件」 | `if not path.is_symlink(): continue` —— `not` 写反，所有正常文件都被跳过 | 条件里的 not 要照逻辑念一遍：「不是链接就跳过」≠ 原意 |
| 依然找不到重复 | `if h not in by_hash:` 被缩进到 `if h is None: continue` 下面，永远到不了 | 写完一段就从下往上扫一眼缩进 |
| 提示「不存在或不是文件夹：…test-dupes--apply」 | 路径和 `--apply` 之间**忘了空格**，被当成一个文件夹名 | 空格是参数的分界 |
| `error: unrecognized arguments: --apply ` | `--apply` 后面带了一个看不见的尾随空格（屏幕上显示不出来） | 参数不要带多余空格；命令看不清就重打一遍 |

**口试（答案在附录 C）**

1. 为什么默认不开 `--apply`，而让它「只报告」？
2. `paths[1:]` 是什么意思？为什么不用 `paths`？
3. 为什么确认要写 `answer.strip().lower() != "yes"`，而不是直接 `answer != "yes"`？

---

## Day 7 · 自动测试、README 与截图

**日期**：2026-12-22

**目标**：给 P2 收尾——用自动测试锁住行为，写好 README，留下运行截图。

**学到的概念**

| 概念 | 一句话 |
|---|---|
| 自动测试 | 写一个程序来检查程序；改完代码跑一遍，全绿才放心 |
| pytest 的约定 | 文件名和函数名都以 `test_` 开头，就会自动被发现并执行 |
| `assert` | 断言：条件不成立，这条测试就失败 |
| `tmp_path` | pytest 给每条测试的一次性空文件夹，互相隔离、自动清理 |
| `subprocess.run` | 像用户在终端那样把脚本真正跑一遍（拿到它的输出） |
| `capture_output=True` | 抓住程序打印的内容（不然看不到） |
| 编码 | Windows 子进程默认用 GBK 输出，要设 `PYTHONIOENCODING=utf-8` 才读得出中文 |
| README | 仓库的门面：用法、输出示例、安全设计、截图、怎么测 |

**测试文件 `tests/test_dupefinder.py` 的要点**

```python
def run_dupefinder(folder, *args, answer=""):
    result = subprocess.run(
        [sys.executable, str(SCRIPT), str(folder), *args],
        input=answer, capture_output=True, text=True, encoding="utf-8",
        env={**os.environ, "PYTHONIOENCODING": "utf-8"},
    )
    return result.stdout

def test_reports_duplicates(tmp_path):
    (tmp_path / "a.txt").write_text("hello", encoding="utf-8")
    (tmp_path / "b.txt").write_text("hello", encoding="utf-8")
    (tmp_path / "c.txt").write_text("world", encoding="utf-8")
    out = run_dupefinder(tmp_path)
    assert "找到1组重复文件" in out
    assert "a.txt" in out and "b.txt" in out and "c.txt" not in out
    assert (tmp_path / "a.txt").exists()   # 默认不删
```

**五个用例**

| 用例 | 检查什么 |
|---|---|
| test_reports_duplicates | 有重复 → 报对组，且**默认不删** |
| test_no_duplicates | 内容都不同 → 提示没有找到 |
| test_empty_folder | 空文件夹 → 不报错 |
| test_apply_needs_yes | --apply 输入 no → 已取消、文件还在 |
| test_apply_deletes_copies | --apply 输入 yes → 删到只剩 1 个 |

**运行结果**

```
python -m pytest
collected 5 items
tests\test_dupefinder.py .....                                   [100%]
5 passed in 0.33s
```

**README**：从 13 字节的 `# duperfinder` 换成完整说明（是什么、怎么找、用法、输出示例、安全设计、运行截图、测试截图、文件清单）。截图两张：`screenshot.png`（程序输出）、`tests.png`（pytest 全绿）。

**这天的坑**

| 现象 | 原因 | 记住 |
|---|---|---|
| README 只粘进去一半（492 字节，到 `python dupefinder.py ...` 就没了） | 粘贴被截断 | 粘完 Ctrl+S，翻到文件末尾看完整不完整；缺了就 Ctrl+A 重贴 |
| 右键菜单找不到 New Folder | VS Code 资源管理器要**悬停**在文件夹名上，右侧才会出现小图标 | 更稳的办法：终端里 `mkdir tests` |
| 截图叫 `屏幕截图 2026-12-22 220757.png` | Windows 截图的默认中文名 | 改名为 `screenshot.png`，和 README 里的引用一字不差 |
| `.pytest_cache/` 出现 | pytest 自动生成的缓存 | 写进 `.gitignore` |

**口试（答案在附录 C）**

1. 为什么测试要用 `subprocess.run` 去「真的跑」脚本，而不是直接 `import` 再调函数？
2. `tmp_path` 是干什么的？如果所有测试都用同一个文件夹会出什么问题？
3. 为什么 `run_dupefinder` 里要设置 `PYTHONIOENCODING=utf-8`？

---

## 附录 A · 每天的工作循环

1. **改**：VS Code 改文件，Ctrl+S 保存
2. **看**：浏览器刷新（Ctrl+F5）；不对就 F12 → Console 看报错
3. **提交**：GitHub Desktop → 看 Changes 确认改了什么 → Summary 删掉灰字、自己写一句 → Commit to main
4. **推送**：点 Push origin
5. **验证**：刷新仓库网页；Pages 要等 1–2 分钟

> 记住：**本地改 ≠ 线上变**。commit 是本地存档，push 才是上传。

## 附录 B · 术语表

| 词 | 人话 |
|---|---|
| 工作区 | 你电脑上那个文件夹 |
| commit | 一次本地存档 + 一句话说明 |
| push | 上传到 GitHub |
| clone | 把 GitHub 的仓库复制到本地 |
| branch（分支） | 一条独立的开发线，默认叫 `main` |
| remote（远程） | 本地仓库关联的 GitHub 仓库，名字叫 `origin` |
| GitHub Pages | 把仓库当网站的免费托管 |
| 控制台 / Console | F12 打开，JS 报错都显示在这 |
| `SyntaxError` | 语法错，整个文件不执行 |
| `ReferenceError` | 用了一个不存在的名字，执行到那行才报 |

## 附录 C · 口试题与答案

### Day 0

1. **克隆和推送把东西搬向哪个方向？**
   克隆：GitHub → 本地；推送：本地 → GitHub。
2. **改了文件但忘了 commit，GitHub 网页能看到吗？为什么？**
   看不到。改动只在本机工作区；commit 是本地存档，push 才上传。

### Day 1

1. **`getElementById('result')` 里的 `'result'` 对应 HTML 里的什么？**
   `<p id="result">` 那个元素的 `id`。拿到的是**元素本身**，不是文字。
2. **为什么 `<script src="app.js">` 放在 `</body>` 前，而不是 `<head>`？**
   浏览器从上往下解析，放进 `<head>` 时下面的元素还没创建，`getElementById` 返回 `null`，`addEventListener` 报错。
3. **把 `id="calc"` 改成 `id="go"`，JS 不改，会怎样？**
   按钮完全没反应，控制台报错。

### Day 2

1. **删掉 `return` 会怎样？**
   提示写上去之后代码继续往下跑，最后把结果覆盖成「共 0 天」，提示白写了。
2. **删掉 `+ 1` 会怎样？**
   `d` 不动，`d <= e` 永远成立 → 死循环，页面卡死。
3. **`s > e` 为什么能直接比较两个 Date？**
   JS 比较 Date 时会转成毫秒时间戳（`getTime()`）再比，等价于 `s.getTime() > e.getTime()`。

### Day 3

1. **Pages 为什么等一两分钟？它读哪儿？**
   Pages 读 GitHub 上 `main` 分支最后一次 push 的内容，构建完才替换线上；浏览器还可能缓存，要强刷。
2. **`new Date('2026-12-14')` 和 `new Date(2026, 11, 14)` 的区别？**
   前者是 ISO 日期格式，按 UTC 午夜解析（东八区 = 08:00）；后者按本地时区 00:00。负时区会把日期算到前一天。
3. **为什么 README 里写 `screenshot.png` 而不是中文原名？**
   图片引用是相对路径，文件名必须和仓库里的一字不差；且中文/空格文件名在 URL 里会被编码，容易出问题。

### Day 4

1. **`python dupefinder.py .` 里的 `.` 是什么意思？**
   当前目录。等价于把当前文件夹的完整路径写上去。
2. **为什么报错说 "can't open file" 时，第一反应要看提示符？**
   提示符显示你当前在哪个目录。`python 文件名` 是去**当前目录**找这个文件；提示符是 `C:\Users\long` 而文件在项目目录里，自然找不到。用 `dir` 能验证文件在不在。
3. **`if not root.exists(): … return` 之后，为什么 `count = 0` 要退回到 4 格缩进？**
   Python 靠缩进判断代码属于谁。`count = 0` 缩进 8 格，就属于 `if` 块内部——块里已经 `return` 了，这行永远不会执行。退回 4 格（Shift+Tab）才是回到函数主体、`if` 之外。

### Day 5

1. **为什么先按大小分组，而不是直接对每个文件算 SHA-256？**
   哈希要把整个文件读完，慢。大小不同的文件**内容肯定不同**；先按大小筛一遍，只有「大小相同」的少数文件才需要算指纹。
2. **`by_hash` 的键和值分别是什么？**
   键是 64 位十六进制指纹字符串；值是这个指纹对应的一组文件路径。
3. **如果把 `if size not in by_size: by_size[size] = []` 删掉会怎样？**
   第一次遇到的 size 在字典里没有列表，`by_size[size].append(path)` 会抛 `KeyError`（键不存在）。先建空列表再 append 才不会出错。

### Day 6

1. **为什么默认不开 `--apply`，而让它「只报告」？**
   删除不可逆（`unlink()` 不进回收站）。安全原则是：默认行为必须是最安全的那个，危险操作要用户显式加参数选择（opt-in）。想误删也得同时加 `--apply` 并输入 `yes`，两道闸门。
2. **`paths[1:]` 是什么意思？为什么不用 `paths`？**
   切片从下标 1 到末尾 = 除第一个以外的所有路径。这样每组永远保留一个文件，不会把同一个内容的全部副本删光。
3. **为什么确认要写 `answer.strip().lower() != "yes"`？**
   用户可能输入 `Yes`、` YES `、带空格或大小写不同；先用 `strip()` 去空格、`lower()` 转小写再比较，减少因为格式不同被误判为取消。只有明确等同 `yes` 才删，其余一律取消。

### Day 7

1. **为什么测试要用 `subprocess.run` 去「真的跑」脚本，而不是直接 `import` 再调函数？**
   这是黑盒测试——从“用户在终端里敲命令”的角度验证：参数解析、打印输出、是否真的删了文件都检查到。它不依赖内部函数名，内部怎么改，只要行为不变，测试就仍然成立。
2. **`tmp_path` 是干什么的？共用同一个文件夹会怎样？**
   pytest 给每条测试一个全新的临时文件夹，互不干扰、跑完自动清理。共用的话，一条测试留下的文件会影响另一条（比如 `--apply` 已经删过文件，另一条再测就找不到）。
3. **为什么设 `PYTHONIOENCODING=utf-8`？**
   Windows 下 Python 输出到管道时默认用 GBK 编码，而测试按 UTF-8 去读，中文会乱码、断言对不上。设成 UTF-8 让父进程和子进程编码一致。
