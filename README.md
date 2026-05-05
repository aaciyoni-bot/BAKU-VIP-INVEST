<!DOCTYPE html>
<html lang="he" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Baku VIP Invest | אזרבייג'ן נדל"ן</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Heebo:wght@300;400;600;800&display=swap" rel="stylesheet">
    <!-- FontAwesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: { sans: ['Heebo', 'sans-serif'] },
                    colors: {
                        gold: '#D4AF37',
                        dark: '#1A1A24',
                        card: '#242430'
                    }
                }
            }
        }
    </script>
    <style>
        body { font-family: 'Heebo', sans-serif; background-color: #1A1A24; color: #fff; }
        .glass { background: rgba(36, 36, 48, 0.7); backdrop-filter: blur(10px); border: 1px solid rgba(255,255,255,0.1); }
        .gradient-text { background: linear-gradient(to right, #D4AF37, #FFF8DC); -webkit-background-clip: text; -webkit-text-fill-color: transparent; }
    </style>
</head>
<body class="antialiased selection:bg-gold selection:text-dark">

    <!-- Navbar -->
    <nav class="fixed w-full z-50 glass px-6 py-4 transition-all">
        <div class="max-w-7xl mx-auto flex justify-between items-center">
            <div class="text-2xl font-bold gradient-text tracking-wider">BAKU <span class="text-white">VIP</span></div>
            <div class="hidden md:flex space-x-8 space-x-reverse text-sm font-semibold">
                <a href="#properties" class="hover:text-gold transition">נכסים נבחרים</a>
                <a href="#tour" class="hover:text-gold transition text-gold">סיור המשקיעים</a>
                <a href="#legal" class="hover:text-gold transition">ביטחון משפטי</a>
            </div>
            <a href="#tour" class="bg-gold text-dark px-6 py-2 rounded-full font-bold hover:bg-white transition shadow-[0_0_15px_rgba(212,175,55,0.4)]">הזמן סיור עכשיו</a>
        </div>
    </nav>

    <!-- Hero Section -->
    <header class="relative h-screen flex items-center justify-center text-center">
        <div class="absolute inset-0 bg-[url('https://images.unsplash.com/photo-1603565816030-6b389eeb23cb?q=80&w=2070&auto=format&fit=crop')] bg-cover bg-center opacity-40"></div>
        <div class="absolute inset-0 bg-gradient-to-b from-transparent to-dark"></div>
        <div class="relative z-10 max-w-4xl px-4">
            <h1 class="text-5xl md:text-7xl font-extrabold mb-6 drop-shadow-lg">השקעת הנדל"ן הבאה שלכם <br><span class="gradient-text">באזרבייג'ן</span></h1>
            <p class="text-xl md:text-2xl mb-10 text-gray-300">הזדמנות בלעדית למשקיעים: בעלות מלאה בטאבו, מנגנון נאמנות ישראלי מחמיר, ופוטנציאל תשואה אדיר במרחק 3 שעות טיסה.</p>
            <a href="#tour" class="inline-block bg-gold text-dark text-lg px-10 py-4 rounded-full font-bold hover:scale-105 transition-transform duration-300 shadow-xl">
                <i class="fa-solid fa-plane-departure ml-2"></i> שריין מקום בסיור VIP
            </a>
        </div>
    </header>

    <!-- Properties Section -->
    <section id="properties" class="py-20 px-4 max-w-7xl mx-auto">
        <h2 class="text-4xl font-bold mb-2 text-center">נכסי פרימיום <span class="text-gold">לשיווק מיידי</span></h2>
        <p class="text-center text-gray-400 mb-12">נכסים מסוננים בקפידה במתחמי Sea Breeze ובמרכז באקו</p>
        
        <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <!-- Property Card 1 -->
            <div class="glass rounded-2xl overflow-hidden group">
                <div class="relative h-64 overflow-hidden">
                    <img src="https://images.unsplash.com/photo-1512917774080-9991f1c4c750?q=80&w=2070&auto=format&fit=crop" alt="Villa" class="w-full h-full object-cover group-hover:scale-110 transition duration-500">
                    <div class="absolute top-4 right-4 bg-gold text-dark text-xs font-bold px-3 py-1 rounded-full">Sea Breeze Resort</div>
                </div>
                <div class="p-6">
                    <h3 class="text-2xl font-bold mb-2">Polo Residences - וילת נופש</h3>
                    <ul class="text-gray-400 text-sm mb-4 space-y-2">
                        <li><i class="fa-solid fa-bed text-gold ml-2"></i> 3 חדרים | <i class="fa-solid fa-ruler-combined text-gold mx-2"></i> 85 מ"ר</li>
                        <li><i class="fa-solid fa-water text-gold ml-2"></i> גישה לבריכה פרטית וחוף הים</li>
                    </ul>
                    <div class="flex justify-between items-end border-t border-gray-700 pt-4">
                        <div>
                            <div class="text-xs text-gray-400">מחיר משוער</div>
                            <div class="text-xl font-bold text-gold">$65,000</div>
                        </div>
                        <button class="text-sm bg-white text-dark px-4 py-2 rounded-lg font-bold hover:bg-gold transition">צפה במפרט</button>
                    </div>
                </div>
            </div>

            <!-- Property Card 2 -->
            <div class="glass rounded-2xl overflow-hidden group">
                <div class="relative h-64 overflow-hidden">
                    <img src="https://images.unsplash.com/photo-1600596542815-ffad4c1539a9?q=80&w=2075&auto=format&fit=crop" alt="Apartment" class="w-full h-full object-cover group-hover:scale-110 transition duration-500">
                    <div class="absolute top-4 right-4 bg-gold text-dark text-xs font-bold px-3 py-1 rounded-full">Baku City Center</div>
                </div>
                <div class="p-6">
                    <h3 class="text-2xl font-bold mb-2">Fairmont Towers - דירת יוקרה</h3>
                    <ul class="text-gray-400 text-sm mb-4 space-y-2">
                        <li><i class="fa-solid fa-bed text-gold ml-2"></i> 2 חדרים | <i class="fa-solid fa-ruler-combined text-gold mx-2"></i> 60 מ"ר</li>
                        <li><i class="fa-solid fa-city text-gold ml-2"></i> נוף פנורמי לים הכספי</li>
                    </ul>
                    <div class="flex justify-between items-end border-t border-gray-700 pt-4">
                        <div>
                            <div class="text-xs text-gray-400">מחיר משוער</div>
                            <div class="text-xl font-bold text-gold">$55,000</div>
                        </div>
                        <button class="text-sm bg-white text-dark px-4 py-2 rounded-lg font-bold hover:bg-gold transition">צפה במפרט</button>
                    </div>
                </div>
            </div>

            <!-- Property Card 3 -->
            <div class="glass rounded-2xl overflow-hidden flex flex-col justify-center items-center text-center p-8 border-2 border-dashed border-gray-600 hover:border-gold transition cursor-pointer">
                <i class="fa-solid fa-building-circle-check text-5xl text-gray-500 mb-4"></i>
                <h3 class="text-xl font-bold mb-2">למאגר הנכסים המלא</h3>
                <p class="text-sm text-gray-400">גישה מלאה למתווכים בלבד. התחבר למערכת ה-CRM לצפייה במלאי העדכני.</p>
                <button class="mt-6 border border-gold text-gold px-6 py-2 rounded-full hover:bg-gold hover:text-dark transition">התחברות שותפים</button>
            </div>
        </div>
    </section>

    <!-- The VIP Tour Booking Widget -->
    <section id="tour" class="py-20 relative">
        <div class="max-w-6xl mx-auto px-4">
            <div class="glass rounded-3xl p-8 md:p-12 flex flex-col md:flex-row gap-12 items-center relative overflow-hidden">
                <!-- Decorative element -->
                <div class="absolute -top-20 -left-20 w-64 h-64 bg-gold rounded-full mix-blend-multiply filter blur-3xl opacity-20"></div>
                
                <div class="w-full md:w-1/2 z-10">
                    <span class="bg-gold/20 text-gold px-4 py-1 rounded-full text-sm font-bold mb-4 inline-block">חוויה של פעם בחיים</span>
                    <h2 class="text-4xl font-extrabold mb-6">48 שעות של <span class="text-gold">הלם חושים</span></h2>
                    <p class="text-gray-300 mb-6 text-lg">
                        הסיור שיוכיח לכם מעל לכל ספק שזו ההשקעה הנכונה. לינה במלונות הפאר של באקו, רכבי שרד צמודים, ארוחות שף, פגישות אישיות עם קבלנים, ליווי עורכי דין, וחתימה מול נוטריון.
                    </p>
                    <ul class="space-y-4 mb-8">
                        <li class="flex items-center"><i class="fa-solid fa-check text-gold ml-3"></i> לינה במלון Fairmont או Four Seasons</li>
                        <li class="flex items-center"><i class="fa-solid fa-check text-gold ml-3"></i> נסיעות ברכבי Mercedes S/V-Class</li>
                        <li class="flex items-center"><i class="fa-solid fa-check text-gold ml-3"></i> פגישות עם קבלנים וסיורים בדירות פרימיום</li>
                        <li class="flex items-center"><i class="fa-solid fa-check text-gold ml-3"></i> סעודות בשרים ופיוז'ן במסעדות המובילות</li>
                    </ul>
                    <div class="text-3xl font-bold border-r-4 border-gold pr-4">
                        2,000 ש"ח בלבד <span class="text-sm text-gray-400 font-normal block mt-1">(מקוזז מסכום הרכישה במעמד החתימה)</span>
                    </div>
                </div>

                <!-- Booking App -->
                <div class="w-full md:w-1/2 bg-dark/80 p-6 md:p-8 rounded-2xl border border-gray-700 shadow-2xl z-10">
                    <h3 class="text-2xl font-bold mb-6 text-center">הזמן מקום בסיור</h3>
                    
                    <div class="mb-6">
                        <label class="block text-sm text-gray-400 mb-2">בחר תאריך יציאה (ימי שני בלבד):</label>
                        <select id="tourDates" class="w-full bg-card border border-gray-600 text-white rounded-lg p-4 focus:outline-none focus:border-gold transition appearance-none">
                            <!-- Populated by JS -->
                        </select>
                    </div>

                    <div class="flex justify-between items-center bg-card p-4 rounded-lg border border-gray-700 mb-6">
                        <div>
                            <div class="text-sm text-gray-400">תפוסת סיור מירבית: 18</div>
                            <div class="font-bold text-lg">מקומות פנויים: <span id="spotsRemaining" class="text-gold text-2xl ml-1">12</span></div>
                        </div>
                        <div class="text-center">
                            <i class="fa-solid fa-users text-3xl text-gray-500"></i>
                        </div>
                    </div>

                    <form class="space-y-4" onsubmit="event.preventDefault(); alert('הבקשה הועברה למערכת החיתום. נציג יחזור אליך בהקדם.');">
                        <input type="text" placeholder="שם מלא" required class="w-full bg-card border border-gray-600 rounded-lg p-3 focus:outline-none focus:border-gold text-white">
                        <input type="tel" placeholder="מספר טלפון" required class="w-full bg-card border border-gray-600 rounded-lg p-3 focus:outline-none focus:border-gold text-white">
                        <button type="submit" class="w-full bg-gold text-dark font-bold text-lg py-4 rounded-lg hover:bg-white transition mt-4">
                            שלם דמי רצינות ושרין מקום
                        </button>
                    </form>
                    <p class="text-xs text-center text-gray-500 mt-4"><i class="fa-solid fa-lock ml-1"></i> תשלום מאובטח. כפוף לחיתום מוקדם (KYC).</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Legal & Security Section -->
    <section id="legal" class="py-20 px-4 max-w-7xl mx-auto border-t border-gray-800">
        <div class="text-center mb-16">
            <h2 class="text-4xl font-bold mb-4">קיר הברזל <span class="text-gold">המשפטי</span></h2>
            <p class="text-gray-400 max-w-2xl mx-auto">יצרנו עבורכם מנגנון סטרילי ומוגן רגולטורית, הפותר את חסמי הלבנת ההון (AML) ומספק לכם 100% ביטחון עד לקבלת המפתח.</p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
            <div class="bg-card p-8 rounded-2xl border-t-4 border-gold">
                <i class="fa-solid fa-shield-halved text-4xl text-gold mb-4"></i>
                <h3 class="text-xl font-bold mb-3">נאמנות בישראל</h3>
                <p class="text-sm text-gray-400">הכסף נשאר בארץ. הפקדת מלוא הסכום בחשבון נאמנות מוסדי בפיקוח עו"ד ישראלי (Escrow). הכסף משוחרר רק כנגד נסח טאבו.</p>
            </div>
            
            <div class="bg-card p-8 rounded-2xl border-t-4 border-gold">
                <i class="fa-solid fa-file-signature text-4xl text-gold mb-4"></i>
                <h3 class="text-xl font-bold mb-3">בעלות מלאה (טאבו)</h3>
                <p class="text-sm text-gray-400">רישום מוחלט בלשכות ה-ASAN הממשלתיות באזרבייג'ן ישירות על שם המשקיע הפרטי. הלקוח מקבל נסח טאבו על שמו.</p>
            </div>

            <div class="bg-card p-8 rounded-2xl border-t-4 border-gold">
                <i class="fa-solid fa-money-bill-transfer text-4xl text-gold mb-4"></i>
                <h3 class="text-xl font-bold mb-3">קומפליינס והעברות</h3>
                <p class="text-sm text-gray-400">אישור מקדים ממחלקות הציות בבנקים בארץ ובבאקו (KYC/AML). העברת SWIFT ישירה ומאובטחת למוכר בחו"ל.</p>
            </div>

            <div class="bg-card p-8 rounded-2xl border-t-4 border-gold">
                <i class="fa-solid fa-handshake-angle text-4xl text-gold mb-4"></i>
                <h3 class="text-xl font-bold mb-3">חברת ניהול ומינוף</h3>
                <p class="text-sm text-gray-400">חתימה על הסכם ניהול ל-10 עד 15 שנים מול חברת הניהול שלנו. אפס התעסקות עבורכם – טיפול בשוכרים, אחזקה וגבייה מלאה.</p>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-dark border-t border-gray-800 py-10 mt-10 text-center text-gray-500">
        <p>מופעל על ידי רשת מתווכי הנדל"ן הבינלאומית. כל הזכויות שמורות &copy; 2026</p>
    </footer>

    <!-- Logic for Calendar and Spots -->
    <script>
        document.addEventListener('DOMContentLoaded', () => {
            const selectElement = document.getElementById('tourDates');
            const spotsElement = document.getElementById('spotsRemaining');
            
            // Function to get the next 4 Mondays
            function getNextMondays(count) {
                const dates = [];
                let d = new Date();
                d.setDate(d.getDate() + (1 + 7 - d.getDay()) % 7); // Find next Monday
                if(d.getDay() !== 1) d.setDate(d.getDate() + 1); // fallback adjusting

                for (let i = 0; i < count; i++) {
                    const nextMon = new Date(d);
                    nextMon.setDate(d.getDate() + (i * 7));
                    
                    const wednesday = new Date(nextMon);
                    wednesday.setDate(nextMon.getDate() + 2);

                    const monStr = nextMon.toLocaleDateString('he-IL', { day: '2-digit', month: '2-digit' });
                    const wedStr = wednesday.toLocaleDateString('he-IL', { day: '2-digit', month: '2-digit' });
                    
                    dates.push({
                        label: `שני - רביעי | ${monStr} - ${wedStr}`,
                        // Simulate random spots between 2 and 18 for demo purposes
                        spots: Math.floor(Math.random() * 15) + 3 
                    });
                }
                return dates;
            }

            const upcomingTours = getNextMondays(4);

            // Populate the dropdown
            upcomingTours.forEach((tour, index) => {
                const option = document.createElement('option');
                option.value = index;
                option.textContent = tour.label;
                selectElement.appendChild(option);
            });

            // Update spots display when date changes
            selectElement.addEventListener('change', (e) => {
                const selectedTour = upcomingTours[e.target.value];
                
                // Animate the number change
                spotsElement.classList.add('opacity-0');
                setTimeout(() => {
                    spotsElement.textContent = selectedTour.spots;
                    
                    // Change color based on availability urgency
                    if(selectedTour.spots <= 5) {
                        spotsElement.className = "text-red-500 text-2xl ml-1 font-extrabold animate-pulse";
                    } else {
                        spotsElement.className = "text-gold text-2xl ml-1 transition-all";
                    }
                    
                    spotsElement.classList.remove('opacity-0');
                }, 300);
            });

            // Trigger initial state
            selectElement.dispatchEvent(new Event('change'));
        });
    </script>
</body>
</html>
