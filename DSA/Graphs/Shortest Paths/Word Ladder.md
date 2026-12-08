**Question**: [Word Ladder](https://leetcode.com/problems/word-ladder/)

**Approach**:
- Treat each word as a node and each valid one-letter replacement as an edge. Keep the dictionary in an `unvisited` hash set. If `endWord` is missing, return zero because it must appear in the sequence.
- Run BFS from `beginWord` with length 1, since the answer counts words including the start. Generate neighbors by replacing one letter at a time with each of the other 25 lowercase letters. Restore the original letter before moving to the next position.
- Erase a dictionary word as soon as it is discovered so it enters the queue only once. BFS processes words in increasing sequence length, so the first time it reaches `endWord`, its length is shortest. If the queue empties first, no valid sequence exists.

TC: $O(NL^2)$ expected time for $N$ dictionary words of length $L$. Each dequeued word generates $25L$ candidates, and hashing each candidate takes $O(L)$ time. Building the set takes $O(NL)$ expected time.

SC: $O(NL)$ auxiliary space for the words stored in the hash set and queue.

**Code**:
```cpp
class Solution {
public:
    int ladderLength(string beginWord, string endWord, vector<string>& wordList) {
        unordered_set<string>unvisited(wordList.begin(), wordList.end());
        // The final word must be in the dictionary.
        if(!unvisited.count(endWord))   return 0;

        queue<pair<string, int>>q;
        // Count the starting word and prevent it from being rediscovered.
        q.push({beginWord, 1});
        unvisited.erase(beginWord);

        while(!q.empty()){
            auto [word, length] = q.front();
            q.pop();

            // BFS reaches the target in the fewest transformations.
            if(word == endWord) return length;

            for(char &letter : word){
                const char original = letter;
                for(char replace = 'a' ; replace <= 'z' ; replace++){
                    if(replace == original) continue;
                    letter = replace;
                    // A successful erase both validates the word and marks it visited.
                    if(unvisited.erase(word)){
                        q.push({word, length+1});
                    }
                }
                // Restore this position so each candidate differs in only one letter.
                letter = original;
            }
        }

        return 0;
    }
};
```
