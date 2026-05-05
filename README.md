<!-- Properties Section with Categories -->
    <section id="properties" class="py-20 px-4 max-w-7xl mx-auto">
        <h2 class="text-4xl font-bold mb-2 text-center">נכסי פרימיום <span class="text-gold">לשיווק מיידי</span></h2>
        <p class="text-center text-gray-400 mb-10">נכסים מסוננים בקפידה במתחמי Sea Breeze ובמרכז באקו</p>
        
        <!-- Category Filters -->
        <div class="flex flex-wrap justify-center gap-4 mb-12" id="categoryFilters">
            <button onclick="filterProperties('all')" class="category-btn active px-6 py-2 rounded-full border border-gold text-gold hover:bg-gold hover:text-dark transition font-bold bg-gold/10">הכל</button>
            <button onclick="filterProperties('villa')" class="category-btn px-6 py-2 rounded-full border border-gray-600 text-gray-300 hover:border-gold hover:text-gold transition">וילות נופש (Sea Breeze)</button>
            <button onclick="filterProperties('luxury')" class="category-btn px-6 py-2 rounded-full border border-gray-600 text-gray-300 hover:border-gold hover:text-gold transition">דירות יוקרה (Baku Center)</button>
            <button onclick="filterProperties('investment')" class="category-btn px-6 py-2 rounded-full border border-gray-600 text-gray-300 hover:border-gold hover:text-gold transition">מתחמי משקיעים מניבים</button>
        </div>

        <!-- Dynamic Properties Grid -->
        <div id="propertiesGrid" class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <!-- Properties will be injected here by JavaScript -->
        </div>
    </section>

    <!-- JS Logic for Properties Database and 30% Markup -->
    <script>
        // זהו "מסד הנתונים" שלך. כאן אתה מוסיף נכסים שמצאת ברשת.
        // originalPrice = המחיר שמצאת בחו"ל. המערכת תוסיף לו 30% אוטומטית.
        const propertiesData = [
            {
                id: 1,
                title: "וילת פולו - קו ראשון לים",
                category: "villa",
                locationTag: "Sea Breeze Resort",
                originalPrice: 50000, // מחיר מקורי דולרי
                image: "https://images.unsplash.com/photo-1512917774080-9991f1c4c750?q=80&w=2070&auto=format&fit=crop",
                rooms: 3,
                size: 85,
                feature: "גישה לבריכה פרטית וחוף הים"
            },
            {
                id: 2,
                title: "פנטהאוז מגדלי הלהבה",
                category: "luxury",
                locationTag: "Baku City Center",
                originalPrice: 75000, 
                image: "https://images.unsplash.com/photo-1600596542815-ffad4c1539a9?q=80&w=2075&auto=format&fit=crop",
                rooms: 4,
                size: 120,
                feature: "נוף פנורמי לים הכספי"
            },
            {
                id: 3,
                title: "דירת סטודיו מניבה לתיירות",
                category: "investment",
                locationTag: "Absheron District",
                originalPrice: 35000, 
                image: "https://images.unsplash.com/photo-1522708323590-d24dbb6b0267?q=80&w=2070&auto=format&fit=crop",
                rooms: 2,
                size: 45,
                feature: "מושכרת ב-Airbnb לאורך כל השנה"
            },
            {
                id: 4,
                title: "וילה לבנה קלאסית",
                category: "villa",
                locationTag: "Sea Breeze Resort",
                originalPrice: 62000, 
                image: "https://images.unsplash.com/photo-1600585154340-be6161a56a0c?q=80&w=2070&auto=format&fit=crop",
                rooms: 5,
                size: 150,
                feature: "גינה פרטית ענקית וחניה כפולה"
            },
            {
                id: 5,
                title: "דירת בוטיק בטיילת",
                category: "luxury",
                locationTag: "Baku Boulevard",
                originalPrice: 58000, 
                image: "https://images.unsplash.com/photo-1502672260266-1c1c24240f58?q=80&w=2073&auto=format&fit=crop",
                rooms: 3,
                size: 75,
                feature: "עיצוב Turnkey אדריכלי מלא"
            }
            // כדי להוסיף בתים חדשים - פשוט תעתיק בלוק כזה (מאחרי הפסיק) ותשנה את הפרטים!
        ];

        const propertiesGrid = document.getElementById('propertiesGrid');
        const categoryButtons = document.querySelectorAll('.category-btn');

        // פונקציה לבניית הכרטיסיות
        function renderProperties(category) {
            propertiesGrid.innerHTML = ''; // ניקוי הלוח

            // סינון לפי קטגוריה
            const filteredData = category === 'all' 
                ? propertiesData 
                : propertiesData.filter(prop => prop.category === category);

            filteredData.forEach(prop => {
                // הוספת ה-30% רווח יזמי בצורה אוטומטית:
                const finalPrice = Math.round(prop.originalPrice * 1.30);
                // עיצוב המספר עם פסיקים (למשל 65,000)
                const formattedPrice = new Intl.NumberFormat('en-US').format(finalPrice);

                const cardHTML = `
                    <div class="glass rounded-2xl overflow-hidden group animate-fade-in">
                        <div class="relative h-64 overflow-hidden">
                            <img src="${prop.image}" alt="${prop.title}" class="w-full h-full object-cover group-hover:scale-110 transition duration-500">
                            <div class="absolute top-4 right-4 bg-gold text-dark text-xs font-bold px-3 py-1 rounded-full">${prop.locationTag}</div>
                        </div>
                        <div class="p-6">
                            <h3 class="text-2xl font-bold mb-2">${prop.title}</h3>
                            <ul class="text-gray-400 text-sm mb-4 space-y-2">
                                <li><i class="fa-solid fa-bed text-gold ml-2"></i> ${prop.rooms} חדרים | <i class="fa-solid fa-ruler-combined text-gold mx-2"></i> ${prop.size} מ"ר</li>
                                <li><i class="fa-solid fa-star text-gold ml-2"></i> ${prop.feature}</li>
                            </ul>
                            <div class="flex justify-between items-end border-t border-gray-700 pt-4">
                                <div>
                                    <div class="text-xs text-gray-400">מחיר שיווק (כולל רווח יזמי)</div>
                                    <div class="text-xl font-bold text-gold">$${formattedPrice}</div>
                                </div>
                                <a href="#tour" class="text-sm bg-white text-dark px-4 py-2 rounded-lg font-bold hover:bg-gold transition">לפרטים וסיור</a>
                            </div>
                        </div>
                    </div>
                `;
                propertiesGrid.innerHTML += cardHTML;
            });
        }

        // פונקציה לטיפול בלחיצות על כפתורי הסינון
        window.filterProperties = function(category) {
            // עדכון עיצוב הכפתורים
            categoryButtons.forEach(btn => {
                btn.classList.remove('border-gold', 'text-gold', 'bg-gold/10', 'active');
                btn.classList.add('border-gray-600', 'text-gray-300');
            });
            event.target.classList.remove('border-gray-600', 'text-gray-300');
            event.target.classList.add('border-gold', 'text-gold', 'bg-gold/10', 'active');

            renderProperties(category);
        };

        // הפעלה ראשונית של האתר
        renderProperties('all');
    </script>
    
    <style>
        /* הוספת אנימציה חלקה לטעינת הכרטיסיות */
        .animate-fade-in {
            animation: fadeIn 0.5s ease-in-out;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
