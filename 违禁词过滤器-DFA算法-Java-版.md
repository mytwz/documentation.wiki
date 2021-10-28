## 违禁词过滤器 DFA算法 
#### 该算法经测试在 13993 个敏感词中过滤 26 个字符的文字耗时为：0 ms
```Java/*
package test1;

import java.io.IOException;
import java.io.UnsupportedEncodingException;
import java.nio.file.Files;
import java.nio.file.Paths;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

/**
 * 
 * Copyright: Copyright (c) 2021 
 * 
 * @ClassName: DFAWords.java
 * @Description: 敏感字节点
 *
 * @version: v1.0.0
 * @author: summer
 * @date: 2021年10月28日 下午4:18:59 
 *
 * Modification History:
 * Date         Author          Version            Description
 *---------------------------------------------------------*
 * 2021年10月28日     summer           v1.0.0               修改原因
 */
class WordNode {
    /*是否敏感词尾*/
    public boolean isEnd;
    /*父节点*/
    public WordNode parentNode;
    /*子节点*/
    public Map<String, WordNode> children = new HashMap<String, WordNode>();
    /*当前词符*/
    public String value = "";
    
    public WordNode getChild(String name){
        return this.children.get(name);
    }
    
    public WordNode addChild(String name) {
        WordNode node = new WordNode();
        node.parentNode = this;
        this.children.put(name, node);
        return node;
    }
}

/**
 * 
 * Copyright: Copyright (c) 2021 
 * 
 * @ClassName: DFAWords.java
 * @Description: DFA 算法对象
 *
 * @version: v1.0.0
 * @author: summer
 * @date: 2021年10月28日 下午4:19:20 
 *
 * Modification History:
 * Date         Author          Version            Description
 *---------------------------------------------------------*
 * 2021年10月28日     summer           v1.0.0               修改原因
 */
public class DFAWords {
    /*树根*/
    public WordNode treeRoot = new WordNode();
    
    /**
    * 在算法树上添加敏感词树枝和树叶
    * @param words
    */
    public void addWords(String[] words) {
        for(String word: words) {
            int wordLength = word.length();
            if(wordLength > 0) {
                WordNode node = this.treeRoot;
                for(String name: word.split("")) {
                	WordNode temp = node.getChild(name);
                    if(temp != null) {
                        node = temp;
                    }
                    else {
                        node = node.addChild(name);
                    }
                }
                node.isEnd = true;
            }
        }
    }    

    /**
    * 搜索敏感词
    * @param word 要过滤的字符串
    * @param strict 严格模式：使用严格模式会将那些没有连在一起的词组也过滤掉，强力去除所有的敏感词
    * @return
    */
    public List<Integer> searchWords(String word, boolean strict){
        List<Integer> words = new ArrayList<Integer>();
        String[] chars = word.split(""); //// 过滤字符串数组
        // 确保敏感词索引树有内容
        if(chars.length > 0 && this.treeRoot != null) {
            WordNode node = this.treeRoot;
            List<Integer> vwords = new ArrayList<Integer>(); // 找到的每个单词
            List<Integer> alone = new ArrayList<Integer>(); // 找到开头没有结尾的单词
            String str = ""; // 每一个需要匹配的字符
            WordNode chilhNode = null; // 找到的节点
            boolean complete = false; // 是否全部搜索完毕
            // 先找到连着的
            for (int i = 0; i < chars.length; i++) {
                str = chars[i];
                chilhNode = node.getChild(str);
                if(chilhNode == null) {
                    //重新开始下个敏感词检测
                    node = this.treeRoot;
                    vwords.clear();
                }
                chilhNode = node.getChild(str);
                if(chilhNode != null) {
                    node = chilhNode;
                    vwords.add(i);
                    if(chilhNode.isEnd) {
                        words.addAll(vwords);
                        vwords.clear();
                    }
                }
            }
            // 再找到所有散落的
            if(strict) do {
                vwords.clear();
                node = this.treeRoot;
                for (int i = 0; i < chars.length; i++) {
                    if(words.contains(i) || alone.contains(i)) continue; // 排除已经找到了的和只有一部分构不成整个屏蔽词的
                    str = chars[i];
                    chilhNode = node.getChild(str);
                    if(chilhNode != null) {
                        node = chilhNode;
                        vwords.add(i);
                        if(chilhNode.isEnd) {
                            words.addAll(vwords);
                            node = this.treeRoot;
                        }
                    }
                }
                if(node.isEnd == false) {
                	alone.addAll(vwords);
                }
                complete = vwords.size() == 0;
            } while (complete == false);
        }
        return words;
    }
    
    public String filter(String word) {
        return this.filter(word, "*", true);
    }
    
    public String filter(String word, boolean strict) {
        return this.filter(word, "*", strict);
    }
    
    public String filter(String word, String repStr, boolean strict) {
        StringBuffer words = new StringBuffer(word);
        for (int i : this.searchWords(word,strict)) {
            words.replace(i, i + 1, repStr);
        }
        return words.toString();
    }
    
    public static void main(String[] args) {
        try {
              
            String textString = new String(Files.readAllBytes(Paths.get("D:\\mgck2017\\key.txt")),"UTF-8");
            String[] words = textString.split("\\|");
            DFAWords dfa = new DFAWords();
            long time = System.currentTimeMillis();
            dfa.addWords(words);
            dfa.addWords(new String[] { "你好" });
            System.out.println(String.format("建树耗时：%d", System.currentTimeMillis() - time));
            time = System.currentTimeMillis();
            System.out.println(dfa.filter("你特风台八好你路湾是花码热2009第一号人肉搜索令好"));
            System.out.println(String.format("过滤耗时：%d", System.currentTimeMillis() - time));
        } catch (UnsupportedEncodingException e) {
            e.printStackTrace();
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
    
}



```