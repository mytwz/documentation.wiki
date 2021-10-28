### 该算法经测试在 13993 个敏感词中过滤 26 个字符的文字耗时为：0.255859375 ms

```JavaScript

    
//敏感词树结构
class WordNode {

    constructor() {
        //是否敏感词尾
        this.isEnd = false;
        //父节点
        this.parentNode;
        //子节点
        this.children;
        this.value;
        this.children = {};
    }

    getChild(name) {
        return this.children[name];
    }

    addChild(char) {
        let node = new WordNode();
        node.value = char;
        node.parentNode = this;
        this.children[char] = node;
        return node;
    }
}

/**
 * 违禁词过滤器 DFA算法
 */
class BannedWordFilter {
    constructor() {
        // 脏词库构造的 DFA 敏感词索引树结构
        this.treeRoot = new WordNode();//树根
        this.treeRoot.value = '';//初始化赋值
    }
    /**
     * 搜索是否符合的关键字
     * @param {String} word 字符串
     */
    findContainWord(word = "") {
        let words = [];
        let charCount = word.length;
        let node = this.treeRoot;
        // 确保敏感词索引树有内容
        if (charCount > 0 && this.treeRoot) {
            let vwords = []; // 找到的每个单词
            let alone = []; // 找到开头没有结尾的单词
            let char = ""; // 每一个需要匹配的字符
            let chars = word.split(""); // 过滤字符串数组
            let chilhNode = null; // 找到的节点
            let complete = false;// 是否全部搜索完毕
            // 先找到连着的
            for (let i = 0; i < charCount; i++) {
                char = chars[i];
                chilhNode = node.getChild(char);
                if (!chilhNode) {
                    //重新开始下个敏感词检测
                    node = this.treeRoot;
                    vwords = [];
                }
                chilhNode = node.getChild(char);
                if (chilhNode) {
                    node = chilhNode;
                    vwords.push(i);
                    if(chilhNode.isEnd) {
                        words = words.concat(vwords);
                        vwords = [];
                    }
                }
            }
            // 再找到所有散落的
            do {
                vwords = [];
                node = this.treeRoot;
                for (let i = 0; i < charCount; i++) {
                    if(words.concat(alone).includes(i)) continue; // 排除已经找到了的和只有一部分构不成整个屏蔽词的
                    char = chars[i];
                    chilhNode = node.getChild(char);
                    if (chilhNode) {
                        node = chilhNode;
                        vwords.push(i);
                        if(chilhNode.isEnd) {
                            words = words.concat(vwords);
                            node = this.treeRoot;
                        }
                    }
                }
                if(!node.isEnd) {
                    alone = alone.concat(vwords);
                }
                complete = vwords.length == 0;
            } while (complete === false);
        }
        return words;
    }

    /**
     * 在查找树中添加新的关键字
     * @param {Array} dirtyWordArray 
     */
    addWords(dirtyWordArray = []) {
        if (!Array.isArray(dirtyWordArray)) return;
        for (let i = 0, leng = dirtyWordArray.length; i < leng; i++) {
            let word = dirtyWordArray[i];
            let charCount = word.length;
            if (charCount > 0) {
                let node = this.treeRoot;
                for (let j = 0; j < charCount; j++) {
                    let char = word.slice(j, j + 1);
                    let tempNode = node.getChild(char);
                    if (tempNode) {
                        node = tempNode;
                    } else {
                        // 树根
                        node = node.addChild(char)
                    }
                }
                // 词尾标识
                node.isEnd = true;
            }
        }
    }
    /**
     * 检测一个词并返回是否带敏感词和替换敏感词之后的结果
     * @param {String} word 检测的词
     * @param {String} repChar 代替敏感字的字符
     */
    filterWord(word = "", repChar = "*") {
        console.time("filterWord")
        let wordArr = word.split("");
        let words = this.findContainWord(word);
        for(let i of words) wordArr.splice(i, 1, repChar)
        console.timeEnd("filterWord")
        return wordArr.join("");
    }
}

window.BannedWordFilter = new BannedWordFilter();
window.BannedWordFilter.addWords(["你好"])

```