<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>FENIX_F3M</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;600;800&display=swap" rel="stylesheet">
    <style>
        body { font-family: 'Plus Jakarta Sans', sans-serif; background: #0f172a; }
        .glass {
            background: rgba(255, 255, 255, 0.03);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.1);
        }
        .gradient-text {
            background: linear-gradient(90deg, #38bdf8, #818cf8, #fb7185);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        .card-hover:hover {
            transform: translateY(-5px);
            border-color: rgba(56, 189, 248, 0.5);
            box-shadow: 0 10px 30px -10px rgba(56, 189, 248, 0.3);
        }
    </style>
</head>
<body class="text-slate-200">

    <div class="fixed top-0 left-0 w-full h-full overflow-hidden -z-10">
        <div class="absolute top-[-10%] left-[-10%] w-[40%] h-[40%] bg-blue-900/20 rounded-full blur-[120px]"></div>
        <div class="absolute bottom-[-10%] right-[-10%] w-[40%] h-[40%] bg-purple-900/20 rounded-full blur-[120px]"></div>
    </div>

    <div class="container mx-auto px-6 py-12">
        <header class="text-center mb-16">
            <span class="px-4 py-1.5 rounded-full border border-blue-500/30 bg-blue-500/10 text-blue-400 text-sm font-medium mb-4 inline-block">
                v2.0 Beta - (FENIX_F3M)
            </span>
            <h1 class="text-5xl md:text-6xl font-extrabold mb-4 gradient-text">FENIX  BY  F3M</h1>
            <p class="text-slate-400 text-lg max-w-2xl mx-auto">
                เฟรนซ์ผู้พัฒนาเว็บ (FENIX_F3M)
            </p>
        </header>

        <div class="grid grid-cols-1 md:grid-cols-4 gap-6 mb-12">
            <div class="glass p-6 rounded-3xl card-hover transition-all duration-300">
                <div class="w-12 h-12 bg-blue-500/20 rounded-2xl flex items-center justify-center mb-4 text-blue-400">
                    <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 16V8a2 2 0 0 0-1-1.73l-7-4a2 2 0 0 0-2 0l-7 4A2 2 0 0 0 3 8v8a2 2 0 0 0 1 1.73l7 4a2 2 0 0 0 2 0l7-4A2 2 0 0 0 21 16z"></path></svg>
                </div>
                <h3 class="text-slate-400 text-sm mb-1">Users currently online</h3>
                <p class="text-2xl font-bold">12 Users</p>
            </div>
            </div>

        <div class="glass rounded-[2rem] overflow-hidden">
            <div class="p-8 border-b border-white/10 flex justify-between items-center">
                <h2 class="text-2xl font-bold">Live Feed</h2>
                <div class="flex gap-2">
                    <div class="w-3 h-3 bg-red-500 rounded-full animate-pulse"></div>
                    <span class="text-xs text-slate-400 uppercase tracking-widest">Real-time Data</span>
                </div>
            </div>
            
            <div class="p-4 overflow-x-auto">
                <table class="w-full">
                    <thead>
                        <tr class="text-slate-500 text-sm">
                            <th class="px-6 py-4 text-left font-medium uppercase">Source</th>
                            <th class="px-6 py-4 text-left font-medium uppercase">Status</th>
                            <th class="px-6 py-4 text-left font-medium uppercase">Latency</th>
                            <th class="px-6 py-4 text-right font-medium uppercase">Action</th>
                        </tr>
                    </thead>
                    <tbody class="text-sm">
                        <tr class="border-t border-white/5 hover:bg-white/5 transition">
                            <td class="px-6 py-6">
                                <div class="flex items-center gap-3">
                                    <div class="w-8 h-8 rounded-lg bg-emerald-500/20 text-emerald-400 flex items-center justify-center">AR</div>
                                    <span class="font-semibold text-white">#กำลังพัฒนา เร็วๆนี้# </span>
                                </div>
                            </td>
                            <td class="px-6 py-6"><span class="text-emerald-400">● Optimal</span></td>
                            <td class="px-6 py-6 text-slate-400">12ms</td>
                            <td class="px-6 py-6 text-right">
                                <a href="https://images4.alphacoders.com/120/1205933.jpg" target="_blank" class="bg-white/10 hover:bg-white/20 px-4 py-2 rounded-xl transition">Explore</a>
                            </td>
                        </tr>
                        <tr class="border-t border-white/5 hover:bg-white/5 transition">
                            <td class="px-6 py-6">
                                <div class="flex items-center gap-3">
                                    <div class="w-8 h-8 rounded-lg bg-blue-500/20 text-blue-400 flex items-center justify-center">DB</div>
                                    <span class="font-semibold text-white">#กำลังพัฒนา เร็วๆนี้#</span>
                                </div>
                            </td>
                            <td class="px-6 py-6"><span class="text-blue-400">● Syncing</span></td>
                            <td class="px-6 py-6 text-slate-400">45ms</td>
                            <td class="px-6 py-6 text-right">
                                <a href="https://i.pinimg.com/736x/f4/c0/3a/f4c03a282ef7c5824362588e4c824b04.jpg" target="_blank" class="bg-white/10 hover:bg-white/20 px-4 py-2 rounded-xl transition">Explore</a>
                            </td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </div>
    </div>

</body>
</html>
