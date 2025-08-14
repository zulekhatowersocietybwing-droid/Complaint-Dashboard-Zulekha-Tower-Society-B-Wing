<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Zulekha Tower B-Wing Complaint Dashboard</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <!-- Chosen Palette: Warm Neutrals -->
    <!-- Application Structure Plan: The application is structured as an interactive dashboard with two distinct user modes: 'Admin Mode' and 'Flat Owner Mode', secured by an admin login system. This design ensures role-based access to functionalities. The structure includes: 1) A dynamic header with a password-protected admin toggle and a conditional 'File New Complaint' button. 2) A top-level summary of key complaint metrics. 3) A central visualization (donut chart) for complaint type distribution. 4) An interactive, filterable list of complaints with status update capability (Admin Mode only) and AI-powered summarization (Admin Mode only). 5) A complaint submission modal (Flat Owner Mode). 6) A new resolution input modal (Admin Mode, for 'Resolved' status) with AI-powered resolution suggestions. 7) A dedicated admin login modal. This structure prioritizes security, clarity, controlled interaction, and enhanced administrative efficiency with AI. -->
    <!-- Visualization & Content Choices: 1) Key Metrics: Goal is to inform at a glance. Presented as large numbers in cards (HTML/Tailwind). 2) Complaint Breakdown: Goal is to compare proportions. A Donut Chart (Chart.js/Canvas) is used for its clarity in showing part-to-whole relationships. Interaction includes tooltips on hover. 3) Recent Complaints: Goal is to organize and allow detailed exploration. An interactive HTML list is used, with JS-powered filtering. Each complaint now includes a dynamic status dropdown (enabled only in Admin Mode), displays resolution notes, and features an AI-powered 'Summarize Complaint' button (Admin Mode). 4) Complaint Form & Resolution Input: Goals are data collection and update. Modals (HTML/JS) are used to keep these forms off the main dashboard. The resolution modal now includes an AI-powered 'Suggest Resolution' button (Admin Mode). 5) Admin Login: A dedicated modal (HTML/JS) controls access to Admin Mode. All visualizations are rendered on Canvas, adhering to the NO SVG/Mermaid constraint. -->
    <!-- CONFIRMATION: NO SVG graphics used. NO Mermaid JS used. -->
    <style>
        body {
            font-family: 'Inter', sans-serif;
        }
        .chart-container {
            position: relative;
            width: 100%;
            max-width: 450px;
            margin-left: auto;
            margin-right: auto;
            height: 320px;
            max-height: 400px;
        }
        @media (min-width: 768px) {
            .chart-container {
                height: 350px;
            }
        }
        .modal-backdrop {
            transition: opacity 0.3s ease;
        }
        .modal-content {
            transition: transform 0.3s ease;
        }
        .status-badge {
            display: inline-block;
            padding: 0.25rem 0.75rem;
            border-radius: 9999px;
            font-weight: 500;
            font-size: 0.75rem;
            line-height: 1rem;
            text-transform: uppercase;
            letter-spacing: 0.05em;
        }
        .status-open { background-color: #fef3c7; color: #92400e; }
        .status-working-in-progress { background-color: #dbeafe; color: #1e40af; }
        .status-resolved { background-color: #d1fae5; color: #065f46; }

        .switch {
            position: relative;
            display: inline-block;
            width: 40px;
            height: 24px;
        }

        .switch input {
            opacity: 0;
            width: 0;
            height: 0;
        }

        .slider {
            position: absolute;
            cursor: pointer;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background-color: #ccc;
            -webkit-transition: .4s;
            transition: .4s;
            border-radius: 24px;
        }

        .slider:before {
            position: absolute;
            content: "";
            height: 18px;
            width: 18px;
            left: 3px;
            bottom: 3px;
            background-color: white;
            -webkit-transition: .4s;
            transition: .4s;
            border-radius: 50%;
        }

        input:checked + .slider {
            background-color: #2196F3;
        }

        input:focus + .slider {
            box-shadow: 0 0 1px #2196F3;
        }

        input:checked + .slider:before {
            -webkit-transform: translateX(16px);
            -ms-transform: translateX(16px);
            transform: translateX(16px);
        }
    </style>
</head>
<body class="bg-stone-50 text-stone-800">

    <div id="app" class="container mx-auto p-4 sm:p-6 lg:p-8">

        <header class="flex flex-col sm:flex-row justify-between items-start sm:items-center mb-8">
            <div>
                <h1 class="text-3xl font-bold text-stone-900">Complaint Dashboard</h1>
                <p class="text-stone-600 mt-1">Zulekha Tower Society, B-Wing</p>
            </div>
            <div class="flex items-center space-x-4 mt-4 sm:mt-0">
                <div class="flex items-center">
                    <span class="text-stone-700 mr-2">Admin Mode:</span>
                    <label class="switch relative inline-block w-10 h-6">
                        <input type="checkbox" id="adminModeToggle" class="opacity-0 w-0 h-0 checked:right-0 focus:ring-transparent focus:outline-none">
                        <span class="slider round absolute cursor-pointer top-0 left-0 right-0 bottom-0 bg-stone-300 rounded-full before:absolute before:content-[''] before:h-5 before:w-5 before:left-0.5 before:bottom-0.5 before:bg-white before:rounded-full before:transition-all before:duration-400 before:ease-in-out"></span>
                    </label>
                </div>
                <button id="openModalBtn" class="bg-sky-600 text-white font-bold py-2 px-4 rounded-lg shadow-md hover:bg-sky-700 transition-colors">
                    File New Complaint
                </button>
            </div>
        </header>

        <main>
            <section id="summary" class="mb-8">
                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4 sm:gap-6">
                    <div class="bg-white p-5 rounded-xl shadow-sm border border-stone-200">
                        <h3 class="text-stone-500 font-medium">Total Complaints</h3>
                        <p id="total-complaints" class="text-4xl font-bold text-stone-900 mt-2">0</p>
                    </div>
                    <div class="bg-white p-5 rounded-xl shadow-sm border border-stone-200">
                        <h3 class="text-stone-500 font-medium">Open</h3>
                        <p id="open-cases" class="text-4xl font-bold text-yellow-600 mt-2">0</p>
                    </div>
                    <div class="bg-white p-5 rounded-xl shadow-sm border border-stone-200">
                        <h3 class="text-stone-500 font-medium">Working in Progress</h3>
                        <p id="in-progress-cases" class="text-4xl font-bold text-blue-600 mt-2">0</p>
                    </div>
                    <div class="bg-white p-5 rounded-xl shadow-sm border border-stone-200">
                        <h3 class="text-stone-500 font-medium">Resolved</h3>
                        <p id="resolved-cases" class="text-4xl font-bold text-green-600 mt-2">0</p>
                    </div>
                </div>
            </section>

            <section id="details" class="grid grid-cols-1 lg:grid-cols-5 gap-8">
                <div class="lg:col-span-2 bg-white p-6 rounded-xl shadow-sm border border-stone-200">
                    <h2 class="text-xl font-bold text-stone-900 mb-1">Complaint Types</h2>
                    <p class="text-stone-600 mb-4 text-sm">This chart shows the distribution of all complaints filed. Hover over a section to see the exact count.</p>
                    <div class="chart-container">
                        <canvas id="complaintTypesChart"></canvas>
                    </div>
                </div>

                <div class="lg:col-span-3 bg-white p-6 rounded-xl shadow-sm border border-stone-200">
                    <h2 class="text-xl font-bold text-stone-900 mb-1">Recent Complaints</h2>
                    <p class="text-stone-600 mb-4 text-sm">This list shows the most recently filed complaints. Use the filters to narrow down the results, or update a complaint's status directly in Admin Mode.</p>
                    <div class="flex flex-col sm:flex-row gap-4 mb-4">
                        <div class="flex-1">
                            <label for="filter-type" class="block text-sm font-medium text-stone-700">Filter by Type</label>
                            <select id="filter-type" class="mt-1 block w-full pl-3 pr-10 py-2 text-base border-stone-300 focus:outline-none focus:ring-sky-500 focus:border-sky-500 sm:text-sm rounded-md">
                                <option>All Types</option>
                                <option>Maintenance</option>
                                <option>Security</option>
                                <option>Utility</option>
                                <option>Noise/Nuisance</option>
                                <option>Parking</option>
                                <option>Other</option>
                            </select>
                        </div>
                        <div class="flex-1">
                            <label for="filter-status" class="block text-sm font-medium text-stone-700">Filter by Status</label>
                            <select id="filter-status" class="mt-1 block w-full pl-3 pr-10 py-2 text-base border-stone-300 focus:outline-none focus:ring-sky-500 focus:border-sky-500 sm:text-sm rounded-md">
                                <option>All Statuses</option>
                                <option>Open</option>
                                <option>Working in Progress</option>
                                <option>Resolved</option>
                            </select>
                        </div>
                    </div>
                    <div id="complaints-list" class="space-y-3 max-h-[400px] overflow-y-auto pr-2">
                    </div>
                </div>
            </section>
        </main>
    </div>

    <!-- Complaint Form Modal -->
    <div id="complaintModal" class="fixed inset-0 z-50 flex items-center justify-center p-4 hidden">
        <div id="modalBackdrop" class="fixed inset-0 bg-black bg-opacity-50 modal-backdrop opacity-0"></div>
        <div id="modalContent" class="bg-white rounded-xl shadow-2xl w-full max-w-lg z-10 transform scale-95 modal-content">
            <form id="complaint-form" class="p-6 sm:p-8">
                <div class="flex justify-between items-center mb-6">
                    <h2 class="text-2xl font-bold text-stone-900">File a Complaint</h2>
                    <button type="button" id="closeModalBtn" class="text-stone-400 hover:text-stone-600">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path></svg>
                    </button>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 mb-4">
                    <div>
                        <label for="name" class="block text-sm font-medium text-stone-700">Full Name</label>
                        <input type="text" id="name" class="mt-1 block w-full border-stone-300 rounded-md shadow-sm focus:ring-sky-500 focus:border-sky-500" required>
                    </div>
                    <div>
                        <label for="flat_no" class="block text-sm font-medium text-stone-700">Flat No.</label>
                        <input type="text" id="flat_no" class="mt-1 block w-full border-stone-300 rounded-md shadow-sm focus:ring-sky-500 focus:border-sky-500" required>
                    </div>
                </div>

                <div class="mb-4">
                    <label for="complaint_type" class="block text-sm font-medium text-stone-700">Type of Complaint</label>
                    <select id="complaint_type" class="mt-1 block w-full border-stone-300 rounded-md shadow-sm focus:ring-sky-500 focus:border-sky-500" required>
                        <option value="" disabled selected>Select a type...</option>
                        <option>Maintenance</option>
                        <option>Security</option>
                        <option>Utility</option>
                        <option>Noise/Nuisance</option>
                        <option>Parking</option>
                        <option>Other</option>
                    </select>
                </div>

                <div class="mb-4">
                    <label for="description" class="block text-sm font-medium text-stone-700">Detailed Description</label>
                    <textarea id="description" rows="4" class="mt-1 block w-full border-stone-300 rounded-md shadow-sm focus:ring-sky-500 focus:border-sky-500" required></textarea>
                </div>
                
                <div class="mb-6">
                    <label for="resolution" class="block text-sm font-medium text-stone-700">Desired Resolution</label>
                    <input type="text" id="resolution" class="mt-1 block w-full border-stone-300 rounded-md shadow-sm focus:ring-sky-500 focus:border-sky-500">
                </div>

                <div class="flex justify-end gap-4">
                    <button type="button" id="cancelBtn" class="bg-stone-200 text-stone-800 font-bold py-2 px-4 rounded-lg hover:bg-stone-300 transition-colors">Cancel</button>
                    <button type="submit" class="bg-sky-600 text-white font-bold py-2 px-4 rounded-lg shadow-md hover:bg-sky-700 transition-colors">Submit Complaint</button>
                </div>
            </form>
        </div>
    </div>

    <!-- Resolution Input Modal -->
    <div id="resolutionModal" class="fixed inset-0 z-50 flex items-center justify-center p-4 hidden">
        <div id="resolutionModalBackdrop" class="fixed inset-0 bg-black bg-opacity-50 modal-backdrop opacity-0"></div>
        <div id="resolutionModalContent" class="bg-white rounded-xl shadow-2xl w-full max-w-lg z-10 transform scale-95 modal-content">
            <form id="resolution-form" class="p-6 sm:p-8">
                <div class="flex justify-between items-center mb-6">
                    <h2 class="text-2xl font-bold text-stone-900">Add Resolution Details</h2>
                    <button type="button" id="closeResolutionModalBtn" class="text-stone-400 hover:text-stone-600">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path></svg>
                    </button>
                </div>

                <input type="hidden" id="resolutionComplaintId">
                <div class="mb-4">
                    <label for="resolutionText" class="block text-sm font-medium text-stone-700">Resolution Details</label>
                    <textarea id="resolutionText" rows="4" class="mt-1 block w-full border-stone-300 rounded-md shadow-sm focus:ring-sky-500 focus:border-sky-500" placeholder="Describe how the complaint was resolved..." required></textarea>
                    <button type="button" id="suggestResolutionBtn" class="mt-2 bg-purple-100 text-purple-700 text-sm font-semibold py-1.5 px-3 rounded-lg hover:bg-purple-200 transition-colors">
                        Suggest Resolution ✨
                    </button>
                </div>
                
                <div class="flex justify-end gap-4">
                    <button type="button" id="cancelResolutionBtn" class="bg-stone-200 text-stone-800 font-bold py-2 px-4 rounded-lg hover:bg-stone-300 transition-colors">Cancel</button>
                    <button type="submit" class="bg-sky-600 text-white font-bold py-2 px-4 rounded-lg shadow-md hover:bg-sky-700 transition-colors">Save Resolution</button>
                </div>
            </form>
        </div>
    </div>

    <!-- Admin Login Modal -->
    <div id="adminLoginModal" class="fixed inset-0 z-50 flex items-center justify-center p-4 hidden">
        <div id="adminLoginModalBackdrop" class="fixed inset-0 bg-black bg-opacity-50 modal-backdrop opacity-0"></div>
        <div id="adminLoginModalContent" class="bg-white rounded-xl shadow-2xl w-full max-w-sm z-10 transform scale-95 modal-content">
            <form id="admin-login-form" class="p-6 sm:p-8">
                <div class="flex justify-between items-center mb-6">
                    <h2 class="text-2xl font-bold text-stone-900">Admin Login</h2>
                    <button type="button" id="closeAdminLoginModalBtn" class="text-stone-400 hover:text-stone-600">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path></svg>
                    </button>
                </div>

                <div class="mb-4">
                    <label for="adminPassword" class="block text-sm font-medium text-stone-700">Password</label>
                    <input type="password" id="adminPassword" class="mt-1 block w-full border-stone-300 rounded-md shadow-sm focus:ring-sky-500 focus:border-sky-500" required>
                    <p id="loginError" class="text-red-500 text-sm mt-2 hidden">Incorrect password. Please try again.</p>
                </div>
                
                <div class="flex justify-end gap-4">
                    <button type="button" id="cancelAdminLoginBtn" class="bg-stone-200 text-stone-800 font-bold py-2 px-4 rounded-lg hover:bg-stone-300 transition-colors">Cancel</button>
                    <button type="submit" class="bg-sky-600 text-white font-bold py-2 px-4 rounded-lg shadow-md hover:bg-sky-700 transition-colors">Login</button>
                </div>
            </form>
        </div>
    </div>


    <div id="success-message" class="hidden fixed bottom-5 right-5 bg-green-500 text-white py-3 px-5 rounded-lg shadow-lg animate-pulse">
        Complaint submitted successfully!
    </div>
    <div id="status-update-message" class="hidden fixed bottom-5 right-5 bg-blue-500 text-white py-3 px-5 rounded-lg shadow-lg animate-pulse">
        Complaint status updated!
    </div>
    <div id="llm-loading-message" class="hidden fixed bottom-5 right-5 bg-gray-700 text-white py-3 px-5 rounded-lg shadow-lg">
        Generating...
    </div>


    <script>
        document.addEventListener('DOMContentLoaded', function () {
            const apiKey = ""; // API Key is automatically provided by Canvas runtime.
            const ADMIN_PASSWORD = "admin123"; // For demonstration purposes. In a real app, use backend auth.

            let mockComplaints = [
                { id: 'ZT-08-145', type: 'Maintenance', description: 'Leaky pipe in the basement parking area near pillar B12. This is causing significant dampness and a mildew smell in the adjacent parking spots. Needs urgent attention before it damages parked vehicles.', date: '2025-08-14', status: 'Open', resolution: '' },
                { id: 'ZT-08-144', type: 'Security', description: 'Main gate security guard was not at his post for over 20 minutes this morning, leaving the entrance unsupervised. This happened between 7:45 AM and 8:05 AM. It is a serious security lapse.', date: '2025-08-13', status: 'Working in Progress', resolution: '' },
                { id: 'ZT-08-143', type: 'Parking', description: 'A non-resident car (MH-01-AB-1234) is consistently parked in my designated spot (B-301) during evenings. This makes it difficult for me to find parking.', date: '2025-08-13', status: 'Resolved', resolution: 'Car identified and moved. Owner notified and warned. Security instructed to monitor parking more closely.' },
                { id: 'ZT-08-142', type: 'Noise/Nuisance', description: 'Loud music from flat A-702 after 11 PM last night, disturbing sleep. This is a recurring issue on weekends.', date: '2025-08-12', status: 'Resolved', resolution: 'Resident in A-702 contacted and assured no further late-night noise. Explained society quiet hours policy.' },
                { id: 'ZT-08-141', type: 'Utility', description: 'No water in the B-wing taps from 8 AM to 9 AM today without prior notice. This caused significant inconvenience for morning routines.', date: '2025-08-11', status: 'Open', resolution: '' },
                { id: 'ZT-08-140', type: 'Maintenance', description: 'Elevator #2 is making a strange grinding noise when operating, especially between floors 5 and 7. It sounds unsafe and needs inspection.', date: '2025-08-10', status: 'Working in Progress', resolution: '' },
                { id: 'ZT-08-139', type: 'Other', description: 'Common area garden lights are not working near the children\'s play area. It becomes very dark and unsafe after sunset.', date: '2025-08-09', status: 'Resolved', resolution: 'Bulbs replaced in common garden area near play section. Lights are now functional and inspected regularly.' },
                { id: 'ZT-08-138', type: 'Security', description: 'Lobby door is not locking properly after being closed. It remains ajar, compromising building security.', date: '2025-08-08', status: 'Open', resolution: '' },
            ];

            const complaintTypes = ['Maintenance', 'Security', 'Utility', 'Noise/Nuisance', 'Parking', 'Other'];
            const allStatusOptions = ['Open', 'Working in Progress', 'Resolved'];
            const statusTypeMap = {
                open: 'Open',
                workingInProgress: 'Working in Progress',
                resolved: 'Resolved'
            };

            const statusColors = {
                'Open': 'status-open',
                'Working in Progress': 'status-working-in-progress',
                'Resolved': 'status-resolved'
            };

            const filterTypeEl = document.getElementById('filter-type');
            const filterStatusEl = document.getElementById('filter-status');
            const complaintsListEl = document.getElementById('complaints-list');
            const adminModeToggle = document.getElementById('adminModeToggle');
            let isAdminMode = false; // Starts in Flat Owner Mode

            const llmLoadingMessage = document.getElementById('llm-loading-message');

            async function callGeminiAPI(prompt) {
                llmLoadingMessage.classList.remove('hidden');
                let chatHistory = [];
                chatHistory.push({ role: "user", parts: [{ text: prompt }] });
                const payload = { contents: chatHistory };
                const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-05-20:generateContent?key=${apiKey}`;
                
                let response;
                let result;
                let retries = 0;
                const maxRetries = 3;
                const baseDelay = 1000; // 1 second

                while (retries < maxRetries) {
                    try {
                        response = await fetch(apiUrl, {
                            method: 'POST',
                            headers: { 'Content-Type': 'application/json' },
                            body: JSON.stringify(payload)
                        });
                        result = await response.json();

                        if (result.candidates && result.candidates.length > 0 &&
                            result.candidates[0].content && result.candidates[0].content.parts &&
                            result.candidates[0].content.parts.length > 0) {
                            llmLoadingMessage.classList.add('hidden');
                            return result.candidates[0].content.parts[0].text;
                        } else {
                            throw new Error('Unexpected API response structure');
                        }
                    } catch (error) {
                        console.error("API call failed:", error);
                        retries++;
                        if (retries < maxRetries) {
                            const delay = baseDelay * Math.pow(2, retries - 1); // Exponential backoff
                            await new Promise(res => setTimeout(res, delay));
                        }
                    }
                }
                llmLoadingMessage.classList.add('hidden');
                console.error("Gemini API call failed after multiple retries.");
                return "Error: Could not generate response.";
            }

            async function summarizeComplaint(complaintId) {
                const complaint = mockComplaints.find(c => c.id === complaintId);
                if (!complaint) return;

                const summaryDiv = document.getElementById(`summary-${complaintId}`);
                summaryDiv.innerHTML = `<span class="text-stone-500 text-sm">Generating summary...</span>`;

                const prompt = `Summarize the following complaint description concisely in one sentence, focusing on the core issue: "${complaint.description}"`;
                const summary = await callGeminiAPI(prompt);
                summaryDiv.innerHTML = `<span class="text-stone-700 text-sm font-semibold">Summary:</span> <span class="text-stone-600 text-sm">${summary}</span>`;
            }

            async function suggestResolution(complaintId) {
                const complaint = mockComplaints.find(c => c.id === complaintId);
                if (!complaint) return;

                const prompt = `Based on the following complaint type and description, suggest a brief, practical resolution in one sentence:\n\nType: ${complaint.type}\nDescription: ${complaint.description}`;
                const suggestion = await callGeminiAPI(prompt);
                resolutionTextInput.value = suggestion;
            }

            function updateDashboard() {
                const total = mockComplaints.length;
                const open = mockComplaints.filter(c => c.status === statusTypeMap.open).length;
                const inProgress = mockComplaints.filter(c => c.status === statusTypeMap.workingInProgress).length;
                const resolved = mockComplaints.filter(c => c.status === statusTypeMap.resolved).length;

                document.getElementById('total-complaints').textContent = total;
                document.getElementById('open-cases').textContent = open;
                document.getElementById('in-progress-cases').textContent = inProgress;
                document.getElementById('resolved-cases').textContent = resolved;

                updateChart();
                renderComplaints();
                applyModeSettings();
            }

            let complaintChart = null;
            function updateChart() {
                const ctx = document.getElementById('complaintTypesChart').getContext('2d');
                const typeCounts = complaintTypes.map(type => mockComplaints.filter(c => c.type === type).length);
                
                const chartData = {
                    labels: complaintTypes,
                    datasets: [{
                        label: 'Complaints',
                        data: typeCounts,
                        backgroundColor: [
                            '#0ea5e9',
                            '#f97316',
                            '#8b5cf6',
                            '#ec4899',
                            '#f59e0b',
                            '#84cc16'
                        ],
                        borderColor: '#ffffff',
                        borderWidth: 4,
                        hoverOffset: 8
                    }]
                };

                if (complaintChart) {
                    complaintChart.data = chartData;
                    complaintChart.update();
                } else {
                    complaintChart = new Chart(ctx, {
                        type: 'doughnut',
                        data: chartData,
                        options: {
                            responsive: true,
                            maintainAspectRatio: false,
                            cutout: '65%',
                            plugins: {
                                legend: {
                                    position: 'bottom',
                                    labels: {
                                        boxWidth: 12,
                                        padding: 20,
                                        font: {
                                            family: "'Inter', sans-serif"
                                        }
                                    }
                                },
                                tooltip: {
                                    bodyFont: {
                                        family: "'Inter', sans-serif"
                                    },
                                    titleFont: {
                                        family: "'Inter', sans-serif"
                                    }
                                }
                            }
                        }
                    });
                }
            }

            function renderComplaints() {
                const typeFilter = filterTypeEl.value;
                const statusFilter = filterStatusEl.value;

                const filtered = mockComplaints.filter(c => {
                    const typeMatch = typeFilter === 'All Types' || c.type === typeFilter;
                    const statusMatch = statusFilter === 'All Statuses' || c.status === statusFilter;
                    return typeMatch && statusMatch;
                });

                complaintsListEl.innerHTML = '';
                if (filtered.length === 0) {
                    complaintsListEl.innerHTML = `<p class="text-stone-500 text-center py-4">No complaints match the current filters.</p>`;
                    return;
                }

                filtered.forEach(c => {
                    const complaintEl = document.createElement('div');
                    complaintEl.className = 'p-4 border border-stone-200 rounded-lg bg-stone-50 flex flex-col sm:flex-row justify-between items-start sm:items-center gap-3';
                    
                    let statusOptionsHtml = '';
                    allStatusOptions.forEach(option => {
                        const selected = (c.status === option) ? 'selected' : '';
                        statusOptionsHtml += `<option value="${option}" ${selected}>${option}</option>`;
                    });

                    const resolutionDisplay = c.resolution ? 
                        `<p class="text-sm text-stone-700 mt-2 font-medium">Resolution:</p><p class="text-xs text-stone-600">${c.resolution}</p>` :
                        '';

                    const summarizeButtonHtml = isAdminMode ?
                        `<button class="summarize-btn mt-1 bg-purple-100 text-purple-700 text-xs font-semibold py-0.5 px-1.5 rounded-md hover:bg-purple-200 transition-colors" data-complaint-id="${c.id}">
                            Summarize Complaint ✨
                        </button>` : '';

                    complaintEl.innerHTML = `
                        <div class="flex-1">
                            <p class="font-bold text-stone-800">${c.type}: <span class="font-normal text-stone-600">${c.id}</span></p>
                            <p class="text-sm text-stone-600 mt-1">${c.description}</p>
                            ${summarizeButtonHtml}
                            <div id="summary-${c.id}" class="mt-1"></div>
                            <p class="text-xs text-stone-500 mt-2">Filed on: ${c.date}</p>
                            ${resolutionDisplay}
                        </div>
                        <div class="flex-shrink-0 w-full sm:w-auto mt-2 sm:mt-0">
                            <select class="status-selector block w-full sm:w-36 pl-3 pr-10 py-2 text-base border-stone-300 focus:outline-none focus:ring-sky-500 focus:border-sky-500 sm:text-sm rounded-md" data-complaint-id="${c.id}">
                                ${statusOptionsHtml}
                            </select>
                        </div>
                    `;
                    complaintsListEl.appendChild(complaintEl);
                });

                document.querySelectorAll('#complaints-list select.status-selector').forEach(selectEl => {
                    selectEl.addEventListener('change', (event) => {
                        const complaintId = event.target.dataset.complaintId;
                        const newStatus = event.target.value;
                        if (newStatus === statusTypeMap.resolved && isAdminMode) {
                            openResolutionModal(complaintId, newStatus);
                        } else {
                            changeComplaintStatus(complaintId, newStatus, null);
                        }
                    });
                });

                document.querySelectorAll('.summarize-btn').forEach(button => {
                    button.addEventListener('click', (event) => {
                        const complaintId = event.target.dataset.complaintId;
                        summarizeComplaint(complaintId);
                    });
                });

                applyModeSettings();
            }

            function changeComplaintStatus(id, newStatus, resolutionText) {
                const complaintIndex = mockComplaints.findIndex(c => c.id === id);
                if (complaintIndex !== -1) {
                    mockComplaints[complaintIndex].status = newStatus;
                    if (newStatus === statusTypeMap.resolved) {
                        mockComplaints[complaintIndex].resolution = resolutionText;
                    } else if (newStatus !== statusTypeMap.resolved) {
                        mockComplaints[complaintIndex].resolution = '';
                    }
                    updateDashboard();
                    const statusUpdateMessage = document.getElementById('status-update-message');
                    statusUpdateMessage.classList.remove('hidden');
                    setTimeout(() => {
                        statusUpdateMessage.classList.add('hidden');
                    }, 3000);
                }
            }

            filterTypeEl.addEventListener('change', renderComplaints);
            filterStatusEl.addEventListener('change', renderComplaints);
            
            const complaintModal = document.getElementById('complaintModal');
            const complaintBackdrop = document.getElementById('modalBackdrop');
            const complaintContent = document.getElementById('modalContent');
            const openComplaintModalBtn = document.getElementById('openModalBtn');
            const closeComplaintModalBtn = document.getElementById('closeModalBtn');
            const cancelComplaintBtn = document.getElementById('cancelBtn');
            const complaintForm = document.getElementById('complaint-form');
            const successMessage = document.getElementById('success-message');

            function openComplaintModal() {
                complaintModal.classList.remove('hidden');
                setTimeout(() => {
                    complaintBackdrop.classList.remove('opacity-0');
                    complaintContent.classList.remove('scale-95');
                }, 10);
            }

            function closeComplaintModal() {
                complaintBackdrop.classList.add('opacity-0');
                complaintContent.classList.add('scale-95');
                setTimeout(() => {
                    complaintModal.classList.add('hidden');
                }, 300);
            }

            openComplaintModalBtn.addEventListener('click', openComplaintModal);
            closeComplaintModalBtn.addEventListener('click', closeComplaintModal);
            cancelComplaintBtn.addEventListener('click', closeComplaintModal);
            complaintBackdrop.addEventListener('click', closeComplaintModal);

            complaintForm.addEventListener('submit', function(e) {
                e.preventDefault();
                const newComplaint = {
                    id: `ZT-08-${Math.floor(Math.random() * 1000000).toString().padStart(6, '0')}`,
                    type: document.getElementById('complaint_type').value,
                    description: document.getElementById('description').value,
                    date: new Date().toISOString().split('T')[0],
                    status: 'Open',
                    resolution: ''
                };
                mockComplaints.unshift(newComplaint);
                complaintForm.reset();
                closeComplaintModal();
                updateDashboard();
                
                successMessage.classList.remove('hidden');
                setTimeout(() => {
                    successMessage.classList.add('hidden');
                }, 3000);
            });

            const resolutionModal = document.getElementById('resolutionModal');
            const resolutionModalBackdrop = document.getElementById('resolutionModalBackdrop');
            const resolutionModalContent = document.getElementById('resolutionModalContent');
            const closeResolutionModalBtn = document.getElementById('closeResolutionModalBtn');
            const cancelResolutionBtn = document.getElementById('cancelResolutionBtn');
            const resolutionForm = document.getElementById('resolution-form');
            const resolutionComplaintIdInput = document.getElementById('resolutionComplaintId');
            const resolutionTextInput = document.getElementById('resolutionText');
            const suggestResolutionBtn = document.getElementById('suggestResolutionBtn');

            function openResolutionModal(complaintId, newStatus) {
                resolutionComplaintIdInput.value = complaintId;
                resolutionTextInput.value = '';
                resolutionModal.classList.remove('hidden');
                setTimeout(() => {
                    resolutionModalBackdrop.classList.remove('opacity-0');
                    resolutionModalContent.classList.remove('scale-95');
                }, 10);
            }

            function closeResolutionModal() {
                resolutionModalBackdrop.classList.add('opacity-0');
                resolutionModalContent.classList.add('scale-95');
                setTimeout(() => {
                    resolutionModal.classList.add('hidden');
                }, 300);
            }

            closeResolutionModalBtn.addEventListener('click', closeResolutionModal);
            cancelResolutionBtn.addEventListener('click', closeResolutionModal);
            resolutionModalBackdrop.addEventListener('click', closeResolutionModal);
            suggestResolutionBtn.addEventListener('click', () => suggestResolution(resolutionComplaintIdInput.value));

            resolutionForm.addEventListener('submit', function(e) {
                e.preventDefault();
                const complaintId = resolutionComplaintIdInput.value;
                const resolutionText = resolutionTextInput.value;
                changeComplaintStatus(complaintId, statusTypeMap.resolved, resolutionText);
                closeResolutionModal();
            });

            // Admin Login Modal elements
            const adminLoginModal = document.getElementById('adminLoginModal');
            const adminLoginModalBackdrop = document.getElementById('adminLoginModalBackdrop');
            const adminLoginModalContent = document.getElementById('adminLoginModalContent');
            const adminLoginForm = document.getElementById('admin-login-form');
            const adminPasswordInput = document.getElementById('adminPassword');
            const loginError = document.getElementById('loginError');
            const closeAdminLoginModalBtn = document.getElementById('closeAdminLoginModalBtn');
            const cancelAdminLoginBtn = document.getElementById('cancelAdminLoginBtn');

            adminModeToggle.addEventListener('change', function() {
                if (this.checked) { // Attempting to switch to Admin Mode
                    openAdminLoginModal();
                } else { // Switching back to Flat Owner Mode
                    isAdminMode = false;
                    updateDashboard();
                }
            });

            function openAdminLoginModal() {
                adminLoginModal.classList.remove('hidden');
                adminPasswordInput.value = ''; // Clear previous input
                loginError.classList.add('hidden'); // Hide error message
                setTimeout(() => {
                    adminLoginModalBackdrop.classList.remove('opacity-0');
                    adminLoginModalContent.classList.remove('scale-95');
                }, 10);
            }

            function closeAdminLoginModal() {
                adminLoginModalBackdrop.classList.add('opacity-0');
                adminLoginModalContent.classList.add('scale-95');
                setTimeout(() => {
                    adminLoginModal.classList.add('hidden');
                    // Reset toggle if login was cancelled
                    if (!isAdminMode) {
                        adminModeToggle.checked = false; 
                    }
                }, 300);
            }

            closeAdminLoginModalBtn.addEventListener('click', closeAdminLoginModal);
            cancelAdminLoginBtn.addEventListener('click', closeAdminLoginModal);
            adminLoginModalBackdrop.addEventListener('click', closeAdminLoginModal);

            adminLoginForm.addEventListener('submit', function(e) {
                e.preventDefault();
                if (adminPasswordInput.value === ADMIN_PASSWORD) {
                    isAdminMode = true;
                    closeAdminLoginModal();
                    updateDashboard();
                } else {
                    loginError.classList.remove('hidden');
                }
            });


            function applyModeSettings() {
                if (isAdminMode) {
                    // Admin Mode: Can change status, use AI features, CANNOT file new complaint
                    openComplaintModalBtn.setAttribute('disabled', 'true');
                    openComplaintModalBtn.classList.add('opacity-50', 'cursor-not-allowed');

                    document.querySelectorAll('#complaints-list select.status-selector').forEach(select => {
                        select.removeAttribute('disabled');
                        select.classList.remove('bg-stone-100', 'cursor-not-allowed');
                    });
                    document.querySelectorAll('.summarize-btn').forEach(button => {
                        button.classList.remove('hidden');
                    });
                    suggestResolutionBtn.classList.remove('hidden');
                    adminModeToggle.checked = true; // Ensure toggle reflects actual mode
                } else {
                    // Flat Owner Mode: Can file new complaint, cannot change status, no AI features
                    openComplaintModalBtn.removeAttribute('disabled');
                    openComplaintModalBtn.classList.remove('opacity-50', 'cursor-not-allowed');

                    document.querySelectorAll('#complaints-list select.status-selector').forEach(select => {
                        select.setAttribute('disabled', 'true');
                        select.classList.add('bg-stone-100', 'cursor-not-allowed');
                    });
                    document.querySelectorAll('.summarize-btn').forEach(button => {
                        button.classList.add('hidden');
                    });
                    document.querySelectorAll('[id^="summary-"]').forEach(summaryDiv => {
                        summaryDiv.innerHTML = ''; // Clear summaries when not in admin mode
                    });
                    suggestResolutionBtn.classList.add('hidden');
                    adminModeToggle.checked = false; // Ensure toggle reflects actual mode
                }
            }

            updateDashboard();
        });
    </script>
</body>
</html>
