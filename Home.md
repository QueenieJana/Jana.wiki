<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Digital Journal</title>
    
    <!-- 
      PRESENTATION TALKING POINT 1: TAILWIND CSS
      "Instead of writing hundreds of lines of custom CSS, we used a tool called Tailwind CSS. 
      It lets us style our website directly in the HTML using simple keywords like 'bg-blue-600' for a blue background."
    -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- We are importing a library called Lucide to get beautiful, free icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    
    <style>
        /* Smooth scrolling for a better user experience */
        html { scroll-behavior: smooth; }
        body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; }
        
        /* 
          PRESENTATION TALKING POINT 2: THE HIDDEN CLASS
          "This single line of CSS is the secret to our website. By adding or removing 
          the 'hidden-view' class using JavaScript, we can show the Login screen or the Journal screen instantly!"
        */
        .hidden-view { display: none !important; }
    </style>
</head>
<body class="bg-gray-50 text-gray-800 flex flex-col min-h-screen">

    <!-- Navigation Bar -->
    <nav class="bg-blue-600 text-white shadow-md sticky top-0 z-50">
        <div class="max-w-6xl mx-auto px-4 py-3 flex justify-between items-center">
            
            <!-- Website Logo/Title -->
            <div class="text-xl font-bold flex items-center gap-2">
                <i data-lucide="book-open" class="w-6 h-6"></i>
                Digital Journal
            </div>
            
            <!-- View 1: Guest Links (Visible when NOT logged in) -->
            <div id="nav-guest-links" class="space-x-4">
                <button onclick="openAuthModal('login')" class="hover:text-blue-200 transition-colors font-medium">Log In</button>
                <button onclick="openAuthModal('signup')" class="bg-white text-blue-600 px-4 py-1.5 rounded-full font-bold hover:bg-blue-50 transition-colors shadow-sm">Sign Up</button>
            </div>

            <!-- View 2: User Links (Visible WHEN logged in - Hidden by default) -->
            <div id="nav-user-links" class="hidden-view flex items-center gap-4">
                <span id="welcome-message" class="font-medium bg-blue-700 px-3 py-1 rounded-lg">Welcome, Student!</span>
                <button onclick="logout()" class="hover:text-blue-200 transition-colors font-medium text-sm border border-white/30 px-3 py-1 rounded-full hover:bg-white/10">
                    Log Out
                </button>
            </div>
        </div>
    </nav>

    <!-- GUEST VIEW: What you see before logging in -->
    <div id="guest-view" class="flex-grow flex items-center justify-center py-16 px-4">
        <div class="max-w-2xl text-center">
            <div class="bg-blue-100 w-24 h-24 rounded-full flex items-center justify-center mx-auto mb-6 shadow-inner">
                <i data-lucide="shield-check" class="w-12 h-12 text-blue-600"></i>
            </div>
            <h1 class="text-4xl md:text-5xl font-extrabold text-gray-900 mb-6">Your Digital Computing Journal</h1>
            <p class="text-xl text-gray-600 mb-8 leading-relaxed">
                Welcome to our Introduction to Computing project! This space documents our coding journey, class entries, and study notes. 
                <br><br><b>Please log in or sign up to access the journal.</b>
            </p>
            <button onclick="openAuthModal('signup')" class="bg-blue-600 hover:bg-blue-700 text-white text-lg font-bold py-3 px-10 rounded-full transition-all shadow-lg hover:shadow-xl hover:-translate-y-1 transform">
                Unlock Journal
            </button>
        </div>
    </div>

    <!-- LOGGED IN VIEW: The actual Journal content (Hidden until successful login) -->
    <div id="logged-in-view" class="hidden-view flex-grow flex flex-col w-full">
        
        <!-- Dashboard Header -->
        <header class="bg-white py-10 px-4 text-center border-b border-gray-200 shadow-sm">
            <div class="max-w-3xl mx-auto">
                <h1 class="text-3xl font-extrabold text-gray-900 mb-3">My Computing Notes</h1>
                <p class="text-gray-600 text-lg">A chronicle of our learnings, discoveries, and code snippets.</p>
            </div>
        </header>

        <!-- Main Content Layout (Left column for posts, Right column for sidebar) -->
        <main class="max-w-6xl mx-auto w-full px-4 py-8 flex flex-col md:flex-row gap-8">
            
            <!-- Left Side: Journal Entries Feed -->
            <section class="md:w-2/3">
                <div class="flex justify-between items-center mb-6">
                    <h2 class="text-2xl font-bold text-gray-800 flex items-center gap-2">
                        <i data-lucide="folder-open" class="w-6 h-6 text-blue-500"></i> Class Entries
                    </h2>
                </div>

                <!-- AI Study Assistant Form -->
                <div class="bg-blue-50 rounded-2xl p-6 mb-8 border border-blue-100 shadow-inner">
                    <h3 class="text-lg font-bold text-blue-900 mb-2 flex items-center gap-2">
                        <i data-lucide="sparkles" class="w-5 h-5 text-blue-600"></i> AI Study Assistant
                    </h3>
                    <p class="text-sm text-blue-700 mb-4">What computing topic did you learn today? Let the Gemini AI draft your notes!</p>
                    <div class="flex flex-col sm:flex-row gap-3">
                        <input type="text" id="ai-topic-input" placeholder="e.g. How does RAM work?" class="flex-grow border border-blue-200 rounded-xl px-4 py-2 outline-none focus:ring-2 focus:ring-blue-500 transition-all">
                        <button onclick="generateAIEntry()" id="ai-draft-btn" class="bg-blue-600 hover:bg-blue-700 text-white font-bold px-6 py-2 rounded-xl transition-all shadow-md flex items-center justify-center gap-2 min-w-[140px]">
                            <i data-lucide="pen-tool" class="w-4 h-4"></i> Draft Entry
                        </button>
                    </div>
                    <p id="ai-status" class="text-xs text-blue-600 font-medium mt-2 hidden-view animate-pulse">Thinking...</p>
                </div>

                <div id="journal-feed" class="space-y-6">
                    <!-- Journal Entry 2 -->
                    <article class="bg-white rounded-2xl shadow-sm border border-gray-100 p-6 hover:shadow-md transition-shadow">
                        <div class="flex justify-between items-start mb-4">
                            <div>
                                <h3 class="text-xl font-bold text-gray-900">Module 2: Basics of HTML & CSS</h3>
                                <p class="text-sm text-gray-500 mt-1">Date: Just recently!</p>
                            </div>
                            <span class="bg-green-100 text-green-800 text-xs font-bold px-3 py-1 rounded-full uppercase tracking-wider">Web Dev</span>
                        </div>
                        <p class="text-gray-700 leading-relaxed mb-4">
                            Today we learned how the web works. HTML is the skeleton (like building blocks), and CSS is the paint (colors, fonts). We even learned how to write our first line of code!
                        </p>
                        <!-- Code Snippet Box -->
                        <div class="bg-gray-900 rounded-xl p-4 overflow-x-auto shadow-inner">
                            <pre><code class="text-green-400 text-sm font-mono">&lt;h1&gt;Hello World!&lt;/h1&gt;
&lt;p&gt;This is my first website.&lt;/p&gt;</code></pre>
                        </div>
                    </article>

                    <!-- Journal Entry 1 -->
                    <article class="bg-white rounded-2xl shadow-sm border border-gray-100 p-6 hover:shadow-md transition-shadow">
                        <div class="flex justify-between items-start mb-4">
                            <div>
                                <h3 class="text-xl font-bold text-gray-900">Module 1: Computer Hardware</h3>
                                <p class="text-sm text-gray-500 mt-1">Date: Start of Semester</p>
                            </div>
                            <span class="bg-purple-100 text-purple-800 text-xs font-bold px-3 py-1 rounded-full uppercase tracking-wider">Hardware</span>
                        </div>
                        <p class="text-gray-700 leading-relaxed mb-4">
                            We discussed the fundamental components of a computer system. The CPU is the brain, RAM is the short-term working memory, and the Hard Drive/SSD is for long-term storage.
                        </p>
                    </article>
                </div>
            </section>

            <!-- Right Side: Sidebar Features -->
            <aside class="md:w-1/3 space-y-6">
                <!-- About Project Box -->
                <div class="bg-white rounded-2xl shadow-sm border border-gray-100 p-6">
                    <h3 class="text-lg font-bold text-gray-900 mb-3 flex items-center gap-2">
                        <i data-lucide="info" class="w-5 h-5 text-blue-500"></i> About This Project
                    </h3>
                    <p class="text-gray-600 text-sm mb-4 leading-relaxed">
                        This website was built as a final project for Introduction to Computing. It demonstrates the use of structural HTML, styling with Tailwind CSS, and interactivity via JavaScript.
                    </p>
                </div>
                
                <!-- Interactive Feature Box -->
                <div class="bg-gradient-to-br from-blue-600 to-indigo-700 rounded-2xl shadow-md p-6 text-white relative overflow-hidden">
                    <i data-lucide="bot" class="absolute -bottom-4 -right-4 w-24 h-24 text-white opacity-10"></i>
                    <h3 class="text-lg font-bold mb-2 flex items-center gap-2 relative z-10">
                        <i data-lucide="zap" class="w-5 h-5 text-yellow-300"></i> AI Motivation
                    </h3>
                    <p id="motivation-text" class="text-sm text-blue-100 italic mb-4 min-h-[60px] relative z-10 transition-opacity">Click below to ask the AI for coding motivation!</p>
                    <button onclick="changeMotivation()" id="quote-btn" class="w-full text-sm bg-white text-blue-700 font-bold px-4 py-2 rounded-lg shadow hover:bg-gray-50 transition-colors relative z-10 flex items-center justify-center gap-2">
                        Generate AI Quote
                    </button>
                </div>
            </aside>
        </main>
    </div>

    <!-- AUTHENTICATION MODAL (Popup Window for Login/Signup) -->
    <div id="auth-modal" class="hidden-view fixed inset-0 z-50 flex items-center justify-center bg-gray-900/60 backdrop-blur-sm px-4 transition-opacity">
        <div class="bg-white rounded-3xl shadow-2xl w-full max-w-md overflow-hidden relative">
            
            <!-- Close Button (X) -->
            <button onclick="closeAuthModal()" class="absolute top-5 right-5 text-gray-400 hover:text-gray-800 bg-gray-100 hover:bg-gray-200 rounded-full p-1 transition-colors">
                <i data-lucide="x" class="w-5 h-5"></i>
            </button>

            <div class="p-8">
                <!-- Modal Header -->
                <h2 id="modal-title" class="text-2xl font-bold text-gray-900 mb-1">Welcome Back</h2>
                <p id="modal-subtitle" class="text-sm text-gray-500 mb-6">Please enter your details to sign in.</p>

                <!-- 
                  PRESENTATION TALKING POINT 3: PREVENTING PAGE RELOADS
                  "Notice the 'onsubmit' event here. We use JavaScript to stop the form from 
                  reloading the page. This makes our website feel super fast, like an app on your phone!" 
                -->
                <form id="auth-form" onsubmit="handleAuthSubmit(event)" class="space-y-4">
                    
                    <!-- Name Field (Hidden by default, shown only during Sign Up) -->
                    <div id="name-field-container" class="hidden-view">
                        <label class="block text-sm font-bold text-gray-700 mb-1">Full Name</label>
                        <input type="text" id="name-input" placeholder="e.g. Ada Lovelace" class="w-full border border-gray-300 rounded-xl px-4 py-2.5 focus:ring-2 focus:ring-blue-500 focus:border-blue-500 outline-none transition-all">
                    </div>

                    <!-- Email Field -->
                    <div>
                        <label class="block text-sm font-bold text-gray-700 mb-1">Email Address</label>
                        <input type="email" id="email-input" required placeholder="student@university.edu" class="w-full border border-gray-300 rounded-xl px-4 py-2.5 focus:ring-2 focus:ring-blue-500 focus:border-blue-500 outline-none transition-all">
                    </div>

                    <!-- Password Field -->
                    <div>
                        <label class="block text-sm font-bold text-gray-700 mb-1">Password</label>
                        <input type="password" id="password-input" required placeholder="••••••••" class="w-full border border-gray-300 rounded-xl px-4 py-2.5 focus:ring-2 focus:ring-blue-500 focus:border-blue-500 outline-none transition-all">
                    </div>

                    <!-- Error Message Display Area -->
                    <div id="auth-error" class="hidden-view bg-red-50 text-red-600 text-sm p-3 rounded-lg border border-red-200 flex items-center gap-2">
                        <i data-lucide="alert-circle" class="w-4 h-4"></i>
                        <span id="auth-error-text">Error message goes here</span>
                    </div>

                    <!-- Submit Button -->
                    <button type="submit" id="submit-btn" class="w-full bg-blue-600 hover:bg-blue-700 text-white font-bold py-3 rounded-xl transition-all shadow-md mt-4">
                        Sign In
                    </button>
                </form>

                <!-- Toggle text to switch between Login and Signup -->
                <div class="mt-6 text-center text-sm text-gray-600">
                    <span id="toggle-text">Don't have an account?</span>
                    <button type="button" onclick="toggleAuthMode()" id="toggle-btn" class="text-blue-600 font-bold hover:underline ml-1">Sign Up</button>
                </div>
            </div>
        </div>
    </div>

    <!-- Footer -->
    <footer class="bg-gray-800 text-gray-400 py-6 text-center mt-auto border-t border-gray-900">
        <p class="text-sm font-medium">&copy; 2026 Intro to Computing Project.</p>
        <p class="text-xs mt-1">Built with HTML, Tailwind CSS, and Vanilla JavaScript.</p>
    </footer>

    <!-- JAVASCRIPT: The Brains of the Operation -->
    <script>
        // Draw all the icons on the screen
        lucide.createIcons();

        /* =========================================================================
           JAVASCRIPT VARIABLES (State Management)
           We use variables to remember things while the user is on the website.
           ========================================================================= */
        let isLoginMode = true; // Remembers if the user is looking at Login or Sign Up
        let currentUser = null; // Remembers the name of the user who logged in

        /* =========================================================================
           DOM ELEMENTS (Connecting JS to HTML)
           We find HTML elements using their ID so we can change them with code.
           ========================================================================= */
        const guestView = document.getElementById('guest-view');
        const loggedInView = document.getElementById('logged-in-view');
        const navGuestLinks = document.getElementById('nav-guest-links');
        const navUserLinks = document.getElementById('nav-user-links');
        const welcomeMessage = document.getElementById('welcome-message');
        
        const authModal = document.getElementById('auth-modal');
        const modalTitle = document.getElementById('modal-title');
        const modalSubtitle = document.getElementById('modal-subtitle');
        const nameFieldContainer = document.getElementById('name-field-container');
        const nameInput = document.getElementById('name-input');
        const submitBtn = document.getElementById('submit-btn');
        const toggleText = document.getElementById('toggle-text');
        const toggleBtn = document.getElementById('toggle-btn');
        const authError = document.getElementById('auth-error');
        const authErrorText = document.getElementById('auth-error-text');

        /* =========================================================================
           FUNCTIONS (The actions our website can perform)
           ========================================================================= */

        // 1. Opens the popup window
        function openAuthModal(mode) {
            authModal.classList.remove('hidden-view'); // Make modal visible
            
            // Ensure the popup shows the correct form (Login vs Signup)
            if (mode === 'login' && !isLoginMode) {
                toggleAuthMode();
            } else if (mode === 'signup' && isLoginMode) {
                toggleAuthMode();
            }
        }

        // 2. Closes the popup window
        function closeAuthModal() {
            authModal.classList.add('hidden-view');
            authError.classList.add('hidden-view'); // Clear errors
        }

        // 3. Switches the popup between "Log In" layout and "Sign Up" layout
        function toggleAuthMode() {
            isLoginMode = !isLoginMode; // Flip the variable (true becomes false, etc)
            authError.classList.add('hidden-view');

            if (isLoginMode) {
                // Change text for LOGIN
                modalTitle.textContent = "Welcome Back";
                modalSubtitle.textContent = "Please enter your details to sign in.";
                nameFieldContainer.classList.add('hidden-view'); // Hide Name box
                nameInput.required = false; // Name is no longer required
                submitBtn.textContent = "Sign In";
                toggleText.textContent = "Don't have an account?";
                toggleBtn.textContent = "Sign Up";
            } else {
                // Change text for SIGN UP
                modalTitle.textContent = "Create an Account";
                modalSubtitle.textContent = "Join us to view the computing journal.";
                nameFieldContainer.classList.remove('hidden-view'); // Show Name box
                nameInput.required = true; // Name IS required now
                submitBtn.textContent = "Create Account";
                toggleText.textContent = "Already have an account?";
                toggleBtn.textContent = "Log In";
            }
        }

        // 4. Handles the moment the user clicks "Sign In" or "Create Account"
        function handleAuthSubmit(event) {
            // STOP the page from refreshing! Very important for smooth web apps.
            event.preventDefault(); 
            
            const email = document.getElementById('email-input').value;
            const password = document.getElementById('password-input').value;

            // Simulated Security Check
            if (password.length < 4) {
                authErrorText.textContent = "Password is too weak. Must be at least 4 characters.";
                authError.classList.remove('hidden-view');
                return; // Stop the function here, don't log them in
            }

            // Figure out the user's name
            if (isLoginMode) {
                // If logging in, just take the first part of their email (e.g. 'john' from 'john@email.com')
                currentUser = email.split('@')[0]; 
            } else {
                // If signing up, use the name they typed in the box
                currentUser = nameInput.value;
            }

            // Clear the form boxes for next time
            document.getElementById('auth-form').reset();
            
            // Run the success function
            loginSuccess();
        }

        // 5. Updates the screen when login is successful
        function loginSuccess() {
            closeAuthModal(); // Hide the popup
            
            // Hide the guest content
            guestView.classList.add('hidden-view');
            navGuestLinks.classList.add('hidden-view');

            // Show the private journal content
            loggedInView.classList.remove('hidden-view');
            navUserLinks.classList.remove('hidden-view');

            // Personalize the text
            // We use 'Capitalize' trick to make the name look nice
            const capitalizedName = currentUser.charAt(0).toUpperCase() + currentUser.slice(1);
            welcomeMessage.textContent = `Welcome, ${capitalizedName}!`;
        }

        // 6. Logs the user out
        function logout() {
            currentUser = null; // Erase their name from memory

            // Hide the journal
            loggedInView.classList.add('hidden-view');
            navUserLinks.classList.add('hidden-view');

            // Show the guest screen again
            guestView.classList.remove('hidden-view');
            navGuestLinks.classList.remove('hidden-view');
        }

        
        /* 
          PRESENTATION TALKING POINT 4: APIs and AI
          "To make our app smarter, we used something called an API (Application Programming Interface). 
          An API lets our simple website talk directly to Google's powerful Gemini AI servers. 
          We send it a question, and it sends back text that we display on our page!"
        */

        // Reusable function to call the Gemini API
        async function callGeminiAPI(prompt) {
            // The API Key is injected automatically by our platform environment
            const apiKey = ""; 
            const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`;
            
            // This is the "envelope" we send to the AI containing our question
            const payload = {
                contents: [{ parts: [{ text: prompt }] }]
            };

            try {
                // fetch() is how JavaScript talks to other computers on the internet
                const response = await fetch(apiUrl, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify(payload)
                });
                
                const result = await response.json();
                
                // Dig into the response data to find the exact text the AI wrote
                if (result.candidates && result.candidates[0].content) {
                    return result.candidates[0].content.parts[0].text;
                } else {
                    throw new Error("Invalid response format");
                }
            } catch (error) {
                console.error("API Error:", error);
                return "Oops! The AI is taking a break. Please try again later.";
            }
        }

        // 7. A fun interactive feature using AI for the sidebar
        async function changeMotivation() {
            const textElement = document.getElementById('motivation-text');
            const btnElement = document.getElementById('quote-btn');
            
            // Show loading state
            textElement.textContent = "Asking AI for inspiration...";
            textElement.classList.add('opacity-50');
            btnElement.disabled = true;
            btnElement.innerHTML = '<i data-lucide="loader" class="w-4 h-4 animate-spin"></i> Loading...';
            lucide.createIcons(); // Refresh icons
            
            // Ask Gemini for a quote
            const prompt = "Give me one short, inspiring quote about computer programming, learning to code, or technology. Do not include any extra text, just the quote and the author.";
            const aiQuote = await callGeminiAPI(prompt);
            
            // Update the screen with the result
            textElement.textContent = aiQuote;
            textElement.classList.remove('opacity-50');
            btnElement.disabled = false;
            btnElement.innerHTML = 'Generate AI Quote';
        }

        // 8. Generate a new journal entry using AI
        async function generateAIEntry() {
            const inputElement = document.getElementById('ai-topic-input');
            const topic = inputElement.value.trim();
            const statusText = document.getElementById('ai-status');
            const draftBtn = document.getElementById('ai-draft-btn');
            const feed = document.getElementById('journal-feed');

            if (!topic) {
                // Flash the input red if they try to submit empty
                inputElement.classList.add('border-red-500', 'bg-red-50');
                setTimeout(() => inputElement.classList.remove('border-red-500', 'bg-red-50'), 1000);
                return;
            }

            // UI Loading State
            statusText.textContent = `Drafting notes about "${topic}"...`;
            statusText.classList.remove('hidden-view');
            draftBtn.disabled = true;
            draftBtn.classList.add('opacity-50', 'cursor-not-allowed');

            // Tell Gemini exactly how we want the notes formatted
            const prompt = `Act as a helpful tutor for an 'Introduction to Computing' college class. 
            The student is asking about: "${topic}". 
            Write a 2-3 paragraph journal entry summarizing this topic simply and clearly. 
            Do not use markdown headers (#), just plain text paragraphs. Make it encouraging.`;

            const aiResponse = await callGeminiAPI(prompt);

            // Create a brand new HTML element using JavaScript!
            const newArticle = document.createElement('article');
            newArticle.className = "bg-white rounded-2xl shadow-sm border border-blue-200 p-6 hover:shadow-md transition-shadow relative overflow-hidden";
            
            // Get today's date formatted nicely
            const today = new Date().toLocaleDateString('en-US', { month: 'short', day: 'numeric', year: 'numeric' });

            // We use 'whitespace-pre-wrap' so the AI's paragraph breaks show up correctly
            newArticle.innerHTML = `
                <div class="absolute top-0 left-0 w-1 h-full bg-blue-500"></div>
                <div class="flex justify-between items-start mb-4">
                    <div>
                        <h3 class="text-xl font-bold text-gray-900 flex items-center gap-2">
                            <i data-lucide="sparkles" class="w-5 h-5 text-blue-500"></i> AI Generated Notes: ${topic}
                        </h3>
                        <p class="text-sm text-gray-500 mt-1">Date: ${today}</p>
                    </div>
                    <span class="bg-blue-100 text-blue-800 text-xs font-bold px-3 py-1 rounded-full uppercase tracking-wider">AI Draft</span>
                </div>
                <p class="text-gray-700 leading-relaxed mb-4 whitespace-pre-wrap">${aiResponse}</p>
            `;

            // Add the new article to the top of our feed
            feed.prepend(newArticle);
            lucide.createIcons(); // Draw the new sparkles icon

            // Reset the UI
            inputElement.value = '';
            statusText.classList.add('hidden-view');
            draftBtn.disabled = false;
            draftBtn.classList.remove('opacity-50', 'cursor-not-allowed');
        }
    </script>
</body>
</html>