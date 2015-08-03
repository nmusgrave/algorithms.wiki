## Knapsack: Making Change
Given some target number N and set of coin denominations, return the smallest combination of coins.
Time complexity O(MN), where M is the target value and N is the number of distinct coins. Space O(M)

**greedy approach**: iterate over the given coin values from greatest to smallest. On each iteration, select as many of that coin_value as possible to reach target. Return a combination, where combination[i] denotes denotes number of coin_values[i] in solution. 

However, does not work for all coin denominations.
Proof: Consider US coin system, with 20 cent coin. Find combination for target = 40. Greedy solution selects [25, 10, 5]. Since size(greedy) > size(optimal), the greedy solution is non-optimal.

Complexity: Time O(M), where M is target value. Space O(N), where N is number of coins.

**dynamic programming**: build up array of optimal solutions for target values from 0 to given, where some optimal solution opt is as follows:

opt(i) = for some coin in coin_values: {min of 1 + opt(i - coin)}

    // Complexity: Time O(M N), Space O(M N)
    void make_change(int target) {
        int[] coin_values = [1, 5, 10, 25];

        // number of coins for ith solution
        int[target] cost = new int[target];
        // coin stored for ith solution
        int[target] store = new int[target];
        int min = infinity;
        // build up subproblem solutions
        for (int i = 1; i < target; i++) {
            for (int coin in coin_values) {
                if (cost[i - coin] < min) {
                    cost[i] = cost[i - coin] + 1;
                    min = cost[i];
                    store[i] = coin;
                }
            }
        }
        // backtrace to output final solution
        int i = target;
        while (i > 0) {
            print(store[i]);
            i -= store[i];
        }
    }

# Implement thread-safe circular buffer
A reference to the next writable and readable locations are stored. To distinguish between an empty and a full buffer, there is always one empty slot between tail and head.

Note: if capacity is a power of 2, faster to use (n & buffer.size()) instead of modulo, to wrap around the indices.

    class CircularBuffer {
        int[] buffer;
        // next spot for reading
        int head;
        // next spot for writing
        int tail;
        mutex mtx;
        condition_variable cv_dequeue;
        condition_variable cv_enqueue;

        public CircularBuffer(int capacity) {
            buffer = new int[capacity + 1]; // to account for open slot that is maintained
            head, tail = 0;
            mutex = new mutex();
            cv_dequeue = new condition_variable();
            cv_enqueue = new condition_variable();
        }

        int size() {
           return (tail - head) % buffer.size();
        }

        bool enqueue(int item) {
            mtx.lock();
            // wait until there is space to insert
            while (tail == (head - 1) % buffer.size())
                cv_enqueue.wait();
            buffer[tail] = item;
            tail = (tail + 1) % buffer.size();
            cv_dequeue.signal();
            mtx.unlock();
        }

        int dequeue() {
            mtx.lock();
            // wait until there is an item to read
            while (head == tail)
                cv_dequeue.wait();
            int result = buffer[head];
            head = (head + 1) % buffer.size();
            cv_enqueue.signal();
            mtx.unlock();
            return result;
        }
    }

# [Scheduling: Hosting Guests](http://www.glassdoor.com/Interview/Provide-a-set-of-positive-integers-an-array-of-integers-Each-integer-represent-number-of-nights-user-request-on-Airbnb-QTN_939288.htm)
Given a set of positive integers, where each integer represents the number of nights of a guest's stay. Since a host needs at least one day between each request, adjacent integers can not be selected. Design and implement an algorithm to maximize the number of nights a host is booked for.

Examples:
+ Given: [1, 2, 3] ===&gt; return: 4, by picking 1 and 3
+ Given: [5, 1, 2, 6] ===&gt; return: 11, by picking 5 and 6
+ Given: [5, 1, 2, 6, 20, 2] ===&gt; return: 27, by picking 5, 2, 20


    // Assume at least 3 bookings
    // Complexity: Time O(N), Space O(N)

    int schedule_bookings(int[] schedule) {
        // opt[i] = maximum number of days for first i bookings in schedule
        int opt[] = new int[schedule.length()];
        opt[0] = schedule[0];
        opt[1] = max(schedule[0], schedule[1]);
        opt[2] = max(schedule[0] + schedule[2]), schedule[1]);
        int i = 3;
        while (i < schedule.length()) {
            opt[i] = max(opt[i - 3], opt[i - 2]) + schedule[i], opt[i - 1]);
            i++;
        }
        return opt[schedule.length() - 1];
    }


# Word Search
Given a set of words, and a matrix of letters, find all the words in the matrix that are in the dictionary. (Going across, down or diagonally)  

    Set<String> word_search(Set<String> words, char[][] matrix) {
        Set<String> found;
        return found;
    }



# Airbnb
After the initial housekeeping with recruiters you do 2 phone screens that last ~45 minutes. Coding questions are the average DS and algo, but wrapped in some use scenario context, which is helpful. Mine included: lower/uppercase permutations, simple json parsing, implementing a simple socket based client (could lookup docs online). You need to produce *running code (this is true for both phone and onsite), but that shouldn't make you nervous. Arch/Design questions is what got me. You're expected to know database/relation design, indexing, different layers of caching and lookup optimization as if you do this all day every day. You can answer these Q's in either Sql or NoSql context. Then there are 2 quirky culture/fit interviews. Know why you want to work there, be ready to share some experiences from traveling (and hopefully using AirBnB), and have something new to teach your interviewer in a few minutes. That part is actually fun. All in all a nice experience and anyone you interact with are pleasant and helpful.

# [Airbnb](http://www.glassdoor.com/Interview/1-find-all-the-combinations-of-a-string-in-lowercase-and-uppercase-For-example-string-ab-and-gt-ab-Ab-aB-AB-QTN_582954.htm)
1. find all the combinations of a string in lowercase and   uppercase. For example, string "ab" -&gt; "ab", "Ab", "aB", "AB". So, you will have 2^n (n = number of chars in the string) output strings. The goal is for you to test each of these string and see if it match a hidden string. 2. Implement a simple regex parser which, given a string and a pattern, returns a boolean indicating whether the input matches the pattern. By simple, we mean that the regex can only contain special character: * (star), . (dot), + (plus). The star means what you'd expect, that there will be zero or more of previous character in that place in the pattern. The dot means any character for that position. The plus means one or more of previous character in that place in the pattern. 

	
# Edit distance
Find all words from a dictionary that are x edit distance away. 

# Airbnb
nline editor) with an engineer, which in turn lead to an onsite. The onsite was very long, and had me talking to about 7 different team members (mostly engineers, and one interview with a designer for cultural fit); it lasted the entire day. Lots of tree questions (implement a BST, score sudden-death tournament results with a minimal binary tree data structure, encode an alien dictionary using a tree and then produce a dictionary using topological traversal), and a "rebuild Twitter from the ground up" scaling/architecture question.
 Store a set of sudden-death tournament results in a compact   format (eg. a bit array) and a set of predicted match results (also in a bit array). Score the predictions, giving one point per correctly guessed match, without unpacking the bit array into a more convenient format (ie. you have to traverse the tree in-place). 

# Web
Describe what happens when you enter a url in the web browser  

# Sorting
Sort a list of numbers in which each number is at a distance k from its actual position  

# Intersection
You have a plain with lots of rectangles on it, find out how many of them intersect  

# Non-technical
Some of the culture/personality questions were quite off the wall and hard to answer. For example, explaining to a non-technical interviewer how one would be able to identify elegant code. 
