---
name: batared-filter-test
description: 测试 Batared 内容过滤功能（屏蔽/置顶/白名单）
version: 1.0.0
tools:
  - mcp__playwright__browser_navigate
  - mcp__playwright__browser_evaluate
  - mcp__playwright__browser_wait_for
---

# Batared Filter Test

测试 Batared 内容过滤功能的完整流程。

## 测试覆盖

| 功能 | 测试点 |
|---|---|
| 屏蔽关键词 | 标题、正文、作者名命中时隐藏 |
| 白名单豁免 | 同时命中屏蔽词和白名单时不隐藏 |
| 置顶关键词 | 命中的帖子置顶，命中越多排越前 |
| 置顶 IP | 按 IP 属地置顶 |
| 增量处理 | 滚动后只处理新卡片，旧卡片保持原位 |
| 刷新重置 | 页面刷新后清空容器重新处理 |
| 关键词高亮 | 置顶关键词在卡片中高亮显示 |
| 预加载正文 | 卡片进入视口时异步获取详情页正文 |
| 预加载后更新 | 预加载完成后重新评估卡片，更新屏蔽/置顶状态 |

## 测试流程

### 1. 收集真实数据

用 Playwright 打开小红书首页，收集 feed 卡片数据：

```javascript
// 收集当前页面的卡片数据
(() => {
  const cards = document.querySelectorAll('section.note-item');
  const result = [];
  cards.forEach((card, i) => {
    const anchor = card.querySelector('a[href*="/explore/"]');
    const id = anchor ? anchor.href.match(/\/explore\/([0-9a-zA-Z]+)/)?.[1] : null;
    const text = card.textContent.replace(/\s+/g, ' ').trim().slice(0, 200);
    const ipMatch = text.match(/IP属地[：:·\s]*([\u4e00-\u9fa5]{2,6})/i);
    result.push({
      id: id,
      text: text,
      ip: ipMatch ? ipMatch[1] : null
    });
  });
  return { count: result.length, cards: result };
})()
```

滚动页面收集多组数据模拟增量加载：

```javascript
window.scrollTo(0, document.body.scrollHeight);
// 等待 2 秒后再次收集
```

### 2. 测试核心逻辑

用 Node.js 测试 filterFeeds 逻辑：

```javascript
// 模拟 batared_boost.js 的核心逻辑
function txt(card) { return card.text; }
function getCardId(card) { return card.id ? 'note-' + card.id : null; }

function hit(text, keywords) {
    if (!text || !keywords.length) return false;
    var lower = text.toLowerCase();
    for (var i = 0; i < keywords.length; i++) {
        if (lower.indexOf(keywords[i]) >= 0) return true;
    }
    return false;
}

function hitCount(text, keywords) {
    if (!text || !keywords.length) return 0;
    var lower = text.toLowerCase();
    var count = 0;
    for (var i = 0; i < keywords.length; i++) {
        if (lower.indexOf(keywords[i]) >= 0) count++;
    }
    return count;
}

function simulateFilter(cards, blockKeywords, whitelistKeywords, pinKeywords, processedCards) {
    var newPinItems = [];
    var newNormalItems = [];
    var blockedItems = [];

    for (var i = 0; i < cards.length; i++) {
        var card = cards[i];
        var cardKey = getCardId(card) || ('idx-' + i);

        // 已处理的卡片跳过
        if (processedCards[cardKey]) continue;

        var text = txt(card);
        if (!text) continue;

        // 标记为已处理
        processedCards[cardKey] = true;

        // 评估是否屏蔽
        var blocked = hit(text, blockKeywords);
        if (blocked) {
            var whitelisted = whitelistKeywords.length > 0 && hit(text, whitelistKeywords);
            if (!whitelisted) {
                blockedItems.push(card);
                continue;
            }
        }

        // 评估置顶
        var count = hitCount(text, pinKeywords);
        if (count > 0) {
            newPinItems.push({ card: card, count: count });
        } else {
            newNormalItems.push(card);
        }
    }

    // 置顶卡片按匹配数排序
    newPinItems.sort(function(a, b) { return b.count - a.count; });
    return { pinned: newPinItems, normal: newNormalItems, blocked: blockedItems };
}
```

### 3. 测试用例

#### 3.1 屏蔽关键词

```javascript
var cards = [
    { id: '1', text: '上海美食推荐' },
    { id: '2', text: '175身高穿搭' },
    { id: '3', text: '北京旅游攻略' }
];
var result = simulateFilter(cards, ['175'], [], [], {});
// 预期：blocked = [{ id: '2', text: '175身高穿搭' }]
assert(result.blocked.length === 1);
assert(result.blocked[0].text.includes('175'));
```

#### 3.2 白名单豁免

```javascript
var cards = [
    { id: '1', text: '175身高穿搭 上海' },
    { id: '2', text: '175身高穿搭 北京' }
];
var result = simulateFilter(cards, ['175'], ['上海'], [], {});
// 预期：blocked = 1（只有北京的被屏蔽）
assert(result.blocked.length === 1);
assert(result.blocked[0].text.includes('北京'));
```

#### 3.3 置顶关键词

```javascript
var cards = [
    { id: '1', text: '上海美食推荐' },
    { id: '2', text: '北京旅游攻略' },
    { id: '3', text: '上海不卡颜值高' },
    { id: '4', text: '广州美食探店' }
];
var result = simulateFilter(cards, [], [], ['上海'], {});
// 预期：pinned = 2（上海美食推荐、上海不卡颜值高）
assert(result.pinned.length === 2);
```

#### 3.4 置顶排序（命中越多排越前）

```javascript
var cards = [
    { id: '1', text: '上海美食' },
    { id: '2', text: '上海不卡颜值高' },
    { id: '3', text: '北京旅游' }
];
var result = simulateFilter(cards, [], [], ['上海', '不卡'], {});
// 预期：pinned[0] = 上海不卡颜值高（命中 2 个），pinned[1] = 上海美食（命中 1 个）
assert(result.pinned[0].card.text.includes('不卡'));
assert(result.pinned[0].count === 2);
assert(result.pinned[1].count === 1);
```

#### 3.5 增量处理

```javascript
var processedCards = {};
var cards1 = [{ id: '1', text: '上海美食' }, { id: '2', text: '北京旅游' }];
var result1 = simulateFilter(cards1, [], [], ['上海'], processedCards);
// 预期：pinned = 1, normal = 1

var cards2 = [{ id: '1', text: '上海美食' }, { id: '2', text: '北京旅游' }, { id: '3', text: '上海不卡' }];
var result2 = simulateFilter(cards2, [], [], ['上海'], processedCards);
// 预期：只处理新卡片 id=3，pinned = 1（上海不卡）
assert(result2.pinned.length === 1);
assert(result2.pinned[0].card.id === '3');
```

#### 3.6 刷新重置

```javascript
var processedCards = {};
var cards1 = [{ id: '1', text: '上海美食' }];
simulateFilter(cards1, [], [], ['上海'], processedCards);
// processedCards = { 'note-1': true }

// 模拟刷新：清空 processedCards
processedCards = {};
var cards2 = [{ id: '2', text: '北京旅游' }];
var result = simulateFilter(cards2, [], [], ['上海'], processedCards);
// 预期：重新处理所有卡片
assert(Object.keys(processedCards).length === 1);
```

#### 3.7 预加载正文

```javascript
// 模拟预加载缓存
var prefetchCache = {
    'note-1': { title: '上海美食', desc: '今天去了上海的一家餐厅，味道不错' }
};

// 卡片标题没有关键词，但正文有
var cards = [{ id: '1', text: '美食推荐' }];
var prefetchedText = prefetchCache['note-1'].title + ' ' + prefetchCache['note-1'].desc;
var fullText = cards[0].text + ' ' + prefetchedText;

// 预期：合并后的文本包含"上海"，应该被置顶
assert(hit(fullText, ['上海']));
```

#### 3.8 预加载后更新

```javascript
// 首次处理时，卡片状态为 pending
var processedCards = { 'note-1': 'pending' };
var prefetchCache = {};

// 预加载完成后，缓存更新
prefetchCache['note-1'] = { title: '175身高穿搭', desc: '欢迎咨询' };

// 重新过滤时，检测到 pending + hasPrefetched，应该重新评估
// 预期：命中屏蔽词 175，应该被隐藏
```

### 4. 运行测试

```bash
cd D:/Projects/Batared
node -e "
// 粘贴上面的测试代码
"
```

### 5. 验证 DOM 操作

用 Playwright 注入 batared_boost.js 并验证：

```javascript
// 注入脚本
window.__bataredBoostConfig = {
    filterOn: true,
    keywords: '175,185,186',
    whitelist: '',
    pinKeywords: '上海,不卡',
    pinIPs: '上海'
};

// 验证容器创建
const container = document.getElementById('batared-feed-container');
assert(container !== null);

// 验证置顶卡片
const pinnedCards = container.querySelectorAll('.batared-pinned-card');
assert(pinnedCards.length > 0);

// 验证被屏蔽卡片隐藏
const blockedCards = container.querySelectorAll('[style*="display: none"]');
assert(blockedCards.length > 0);
```

## 测试配置

```javascript
var testConfig = {
    blockKeywords: ['175', '185', '186'],
    whitelistKeywords: [],
    pinKeywords: ['上海', '不卡'],
    pinIPs: ['上海']
};
```

## 常见问题

1. **正文关键词不能屏蔽**：检查 `txt(card)` 是否包含完整文本（标题+正文+作者）
2. **置顶不生效**：检查 `bataredFeedContainer` 是否正确创建，卡片是否被移动到容器中
3. **滚动后旧内容消失**：检查 `bataredProcessedCards` 是否在滚动时被错误清空
4. **刷新后置顶失效**：检查 `bataredOriginalContainer` 引用是否正确
