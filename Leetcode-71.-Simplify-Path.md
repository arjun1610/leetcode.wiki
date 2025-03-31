<h1 data-pm-slice="1 1 []"><span>Simplify Path in Java: Efficient Solution with Stack</span></h1><h2><span>Problem Overview</span></h2><p><span>The goal of the problem is to </span><span><strong>simplify an absolute file path</strong></span><span> for a Unix-style file system. Given a string representing the path, the objective is to return its </span><span><strong>canonical</strong></span><span> or simplified version.</span></p><h3><span><strong>Problem Statement</strong></span></h3><ul data-spread="false"><li><p><span>Given a string </span><code><span>path</span></code><span>, representing an absolute path starting with </span><code><span>/</span></code><span>, simplify the path by resolving directory changes (</span><code><span>.</span></code><span> and </span><code><span>..</span></code><span>).</span></p></li><li><p><span>Return the shortest, most readable equivalent path.</span></p></li></ul><h3><span><strong>Examples</strong></span></h3><h4><span>✅ Example 1:</span></h4><pre><code><span>Input: "/home/"
Output: "/home"</span></code></pre><h4><span>✅ Example 2:</span></h4><pre><code><span>Input: "/../"
Output: "/"
Explanation: Going one level up from root remains at root.</span></code></pre><h4><span>✅ Example 3:</span></h4><pre><code><span>Input: "/home//foo/"
Output: "/home/foo"
Explanation: Consecutive slashes should be treated as a single slash.</span></code></pre><h4><span>✅ Example 4:</span></h4><pre><code><span>Input: "/a/./b/../../c/"
Output: "/c"
Explanation:
- "." means current directory (ignored).
- ".." means to go one level up.</span></code></pre><div><hr></div><h2><span>Solution Approach</span></h2><p><span>We can solve this problem using a </span><span><strong>stack</strong></span><span> to manage directory traversal. Stacks are ideal for this scenario because they follow a </span><span><strong>Last In First Out (LIFO)</strong></span><span> structure, which helps in navigating the file path.</span></p><h3><span><strong>Core Concepts in Unix Path Simplification</strong></span></h3><ol data-spread="false" start="1"><li><p><span><strong>"."</strong></span><span> → Refers to the current directory. It should be ignored.</span></p></li><li><p><span><strong>".."</strong></span><span> → Refers to the parent directory. Remove the top directory from the stack.</span></p></li><li><p><span><strong>"//"</strong></span><span> → Consecutive slashes should be treated as a single slash.</span></p></li><li><p><span><strong>Valid Directory or File Names</strong></span><span> → Add to the stack.</span></p></li></ol><div><hr></div><h2><span>Code Explanation</span></h2><p><span>Here is the implementation for the solution:</span></p><pre><code><span>
class SimplifyPath {
    public String simplifyPath(String path) {
        StringBuilder sb = new StringBuilder();
        StringBuilder res = new StringBuilder();
        res.append("/");
        Deque<String> stack = new ArrayDeque<>();
        
        // Edge case check
        if (path == null || path.isEmpty()) return "";
        if (path.charAt(0) != '/') throw new IllegalArgumentException("Invalid path: Path must start with '/'");

        int i = 1; // Skip the initial '/'
        
        while (i < path.length()) {
            // Extract directory or file name
            while (i < path.length() && path.charAt(i) != '/') {
                sb.append(path.charAt(i));
                i++;
            }
            String curr = sb.toString();

            // Handle special cases
            if (".".equals(curr)) {
                // Do nothing for current directory
            } else if ("..".equals(curr)) {
                // Go one level up (if possible)
                if (!stack.isEmpty()) {
                    stack.pop();
                }
            } else if (!curr.isEmpty()) {
                // Valid directory or file name
                stack.push(curr);
            }

            // Reset for next path segment
            i++;
            sb.delete(0, sb.length());
        }

        // Construct the simplified path
        while (!stack.isEmpty()) {
            // Using removeLast() to get directories in correct order for path construction
            String dir = stack.removeLast(); // Reverse order to maintain hierarchy
            res.append(dir).append("/");
        }
        
        return res.length() == 1 ? res.toString() : res.deleteCharAt(res.length() - 1).toString();
    }
}
</span></code></pre><div><hr></div><h2><span>Step-by-Step Breakdown</span></h2><h3><span><strong>1. Initialize Data Structures</strong></span></h3><ul data-spread="false"><li><p><code><span>StringBuilder sb</span></code><span> → To store each directory or file name as we traverse.</span></p></li><li><p><code><span>StringBuilder res</span></code><span> → To store the final simplified path.</span></p></li><li><p><code><span>Deque&lt;String&gt; stack</span></code><span> → Used as a stack to manage directories.</span></p></li></ul><h3><span><strong>2. Edge Case Handling</strong></span></h3><ul data-spread="false"><li><p><span>If </span><code><span>path</span></code><span> is null or empty, return </span><code><span>""</span></code><span>.</span></p></li><li><p><span>If the path doesn't start with </span><code><span>/</span></code><span>, return </span><code><span>""</span></code><span> as it's invalid.</span></p></li></ul><h3><span><strong>3. Traversing the Path</strong></span></h3><ul data-spread="false"><li><p><span>Iterate through the string using the index </span><code><span>i</span></code><span>.</span></p></li><li><p><span>Extract the directory name using </span><code><span>sb.append()</span></code><span>.</span></p></li><li><p><span>Once a </span><code><span>/</span></code><span> is encountered or end of string is reached, evaluate the directory using </span><code><span>sb.toString()</span></code><span>.</span></p></li></ul><h3><span><strong>4. Directory Evaluation</strong></span></h3><ul data-spread="false"><li><p><span><strong>"."</strong></span><span> → Ignore it (represents current directory).</span></p></li><li><p><span><strong>".."</strong></span><span> → Go one level up using </span><code><span>stack.pop()</span></code><span> if the stack is not empty.</span></p></li><li><p><span><strong>Valid Directory or File Name</strong></span><span> → Push onto the stack using </span><code><span>stack.push()</span></code><span>.</span></p></li></ul><h3><span><strong>5. Construct the Result Path</strong></span></h3><ul data-spread="false"><li><p><span>Pop directories from the stack using </span><code><span>stack.removeLast()</span></code><span> to maintain the correct order.</span></p></li><li><p><span>Append each directory to the result with a trailing </span><code><span>/</span></code><span>.</span></p></li><li><p><span>Remove the extra </span><code><span>/</span></code><span> using </span><code><span>deleteCharAt()</span></code><span> if necessary.</span></p></li></ul><div><hr></div><h2><span>Complexity Analysis</span></h2>
Complexity | Analysis
-- | --
Time Complexity | O(N) - Single pass through the input string, with constant-time stack operations.
Space Complexity | O(N) - Stack space for storing directories. In the worst case, all directories are stored.

<div><hr></div><h2><span>Conclusion</span></h2><p><span>The </span><code><span>simplifyPath()</span></code><span> solution is both </span><span><strong>efficient</strong></span><span> and </span><span><strong>clean</strong></span><span>. It makes good use of stacks to manage directory traversal, ensuring that edge cases like repeated slashes, </span><code><span>.</span></code><span> and </span><code><span>..</span></code><span> are correctly handled.</span></p><p><span>If you liked my explanation, visit my linkedIn here -> <href>www.linkedin.com/in/arjunvarshney</href> </span></p>