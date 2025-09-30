# Hanra-lige-baseball
한라 리그의 선수 기록표입니다.
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>사회인야구 기록 트래커</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@100..900&display=swap');
        body { font-family: 'Inter', sans-serif; }
        ::-webkit-scrollbar { width: 8px; }
        ::-webkit-scrollbar-thumb { background-color: #a8b5c8; border-radius: 4px; }
        ::-webkit-scrollbar-track { background-color: #f0f4f8; }
        .tab-btn.active { border-bottom: 3px solid #10b981; font-weight: 700; color: #10b981; }
        .is-qualified { color: #10b981; font-weight: bold; }
    </style>
    <!-- Chart.js CDN for graphs -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.3/dist/chart.umd.min.js"></script>
    
    <!-- Firebase Imports -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, doc, setDoc, onSnapshot, collection, query, writeBatch, deleteDoc } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";
        import { setLogLevel } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        // Global variables provided by the environment
        const appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';
        const firebaseConfig = typeof __firebase_config !== 'undefined' ? JSON.parse(__firebase_config) : null;
        const initialAuthToken = typeof __initial_auth_token !== 'undefined' ? __initial_auth_token : null;

        let app, db, auth, userId;
        let playersData = [];
        let globalSettings = { leagueGames: 40 }; // Default value
        let isAuthReady = false;

        setLogLevel('Debug');

        // --- Data Structure Definition ---
        const PLAYER_FIELDS = {
            // Player Info (Input)
            '이름': { type: 'string', group: 'info', label: '이름' },
            '포지션': { type: 'string', group: 'info', label: '포지션' },
            'QS': { type: 'number', group: 'pitcher_input', label: 'QS' },

            // Hitter Input Fields (Input)
            '타석': { type: 'number', group: 'hitter_input', label: '타석 (PA)' },
            '안타': { type: 'number', group: 'hitter_input', label: '안타 (H)' },
            '2루타': { type: 'number', group: 'hitter_input', label: '2루타 (2B)' },
            '3루타': { type: 'number', group: '3루타 (3B)', label: '3루타 (3B)' },
            '홈런': { type: 'number', group: 'hitter_input', label: '홈런 (HR)' },
            '타점': { type: 'number', group: 'hitter_input', label: '타점 (RBI)' },
            '득점': { type: 'number', group: 'hitter_input', label: '득점 (R)' },
            '볼넷': { type: 'number', group: 'hitter_input', label: '볼넷 (BB)' },
            '사구': { type: 'number', group: 'hitter_input', label: '사구 (HBP)' },
            '도루': { type: 'number', group: 'hitter_input', label: '도루 (SB)' },
            '도루실패': { type: 'number', group: 'hitter_input', label: '도루실패 (CS)' },
            '피삼진': { type: 'number', group: 'hitter_input', label: '피삼진 (K)' },
            '실책': { type: 'number', group: 'hitter_input', label: '실책 (E)' },
            '병살타': { type: 'number', group: 'hitter_input', label: '병살타 (GDP)' }, // New Field

            // Pitcher Input Fields (Input)
            '경기(투수)': { type: 'number', group: 'pitcher_input', label: '경기수 (G)' },
            '승': { type: 'number', group: 'pitcher_input', label: '승 (W)' },
            '패': { type: 'number', group: 'pitcher_input', label: '패 (L)' },
            '세이브': { type: 'number', group: 'pitcher_input', label: '세이브 (SV)' },
            '홀드': { type: 'number', group: 'pitcher_input', label: '홀드 (HLD)' },
            '소화타자': { type: 'number', group: 'pitcher_input', label: '소화이닝(x3)' },
            '실점': { type: 'number', group: 'pitcher_input', label: '실점 (R)' },
            '자책점': { type: 'number', group: 'pitcher_input', label: '자책점 (ER)' },
            '탈삼진': { type: 'number', group: 'pitcher_input', label: '탈삼진 (K)' },
            '피안타': { type: 'number', group: 'pitcher_input', label: '피안타 (H)' },
            '피홈런': { type: 'number', group: 'pitcher_input', label: '피홈런 (HR)' },
            '피볼넷': { type: 'number', group: 'pitcher_input', label: '피볼넷 (BB)' },
            '피사구': { type: 'number', group: 'pitcher_input', label: '피사구 (HBP)' },

            // Hitter Calculated Fields (Output)
            '타율': { type: 'calculated', group: 'hitter_output', label: '타율 (BA)', rank: true, sort: 'desc' },
            '출루율': { type: 'calculated', group: 'hitter_output', label: '출루율 (OBP)' },
            '장타율': { type: 'calculated', group: 'hitter_output', label: '장타율 (SLG)' },
            'OPS': { type: 'calculated', group: 'hitter_output', label: 'OPS', rank: true, sort: 'desc' },
            '도루 성공률': { type: 'calculated', group: 'hitter_output', label: '도루 성공률 (SB%)' },
            'lsop': { type: 'calculated', group: 'hitter_output', label: '순수장타율 (ISO)' },
            '피삼진율': { type: 'calculated', group: 'hitter_output', label: '피삼진율 (K%)', rank: true, sort: 'asc' }, // Rank for K (lower is better)
            'BB%(타자)': { type: 'calculated', group: 'hitter_output', label: '볼넷율 (BB%)' },
            '홈런': { type: 'number', group: 'hitter_output', label: '홈런 (HR)', rank: true, sort: 'desc' }, // Re-include input field for ranking
            '타점': { type: 'number', group: 'hitter_output', label: '타점 (RBI)', rank: true, sort: 'desc' },
            '득점': { type: 'number', group: 'hitter_output', label: '득점 (R)', rank: true, sort: 'desc' },
            '볼넷': { type: 'number', group: 'hitter_output', label: '볼넷 (BB)', rank: true, sort: 'desc' },
            '도루': { type: 'number', group: 'hitter_output', label: '도루 (SB)', rank: true, sort: 'desc' },
            '피삼진': { type: 'number', group: 'hitter_output', label: '피삼진 (K)', rank: true, sort: 'desc' },

            // Pitcher Calculated Fields (Output)
            '평균자책': { type: 'calculated', group: 'pitcher_output', label: '평균자책 (ERA)', rank: true, sort: 'asc' },
            '승': { type: 'number', group: 'pitcher_output', label: '승 (W)', rank: true, sort: 'desc' },
            '탈삼진': { type: 'number', group: 'pitcher_output', label: '탈삼진 (K)', rank: true, sort: 'desc' },
            'WHIP': { type: 'calculated', group: 'pitcher_output', label: 'WHIP', rank: true, sort: 'asc' },
            '세이브': { type: 'number', group: 'pitcher_output', label: '세이브 (SV)', rank: true, sort: 'desc' },
            '이닝': { type: 'calculated', group: 'pitcher_output', label: '이닝 (IP)', rank: true, sort: 'desc' }, // Calculated IP
            '승률': { type: 'calculated', group: 'pitcher_output', label: '승률 (W-L%)' },
            '피안타율': { type: 'calculated', group: 'pitcher_output', label: '피안타율' },
            'BB%(투수)': { type: 'calculated', group: 'pitcher_output', label: '볼넷율 (BB%)' },
            '9이닝당 탈삼진': { type: 'calculated', group: 'pitcher_output', label: '9이닝당 K' },
            '9이닝당 볼넷': { type: 'calculated', group: 'pitcher_output', label: '9이닝당 BB' },
        };

        // Utility to format number to 3 decimal places or '-'
        const formatStat = (value, isPercent = false) => {
            if (typeof value !== 'number' || isNaN(value) || !isFinite(value)) return '-';
            if (isPercent) return (value * 100).toFixed(1) + '%';
            if (value >= 100) return Math.round(value);
            if (value >= 10) return value.toFixed(1);
            if (value >= 1) return value.toFixed(2);
            return value.toFixed(3).replace('0.', '.');
        };
        
        // Converts a number to its raw number equivalent for sorting
        const getRawValue = (value) => {
            if (typeof value === 'string') {
                return Number(value.replace(/[^0-9.-]/g, '')) || 0;
            }
            return Number(value) || 0;
        };


        // --- Core Calculation Logic ---
        const calculateStats = (player) => {
            const p = { ...player };
            Object.keys(p).forEach(key => {
                if (PLAYER_FIELDS[key] && PLAYER_FIELDS[key].type === 'number') {
                    p[key] = Number(p[key]) || 0;
                }
            });

            // 1. Common Denominators
            const PA = p['타석'];
            // 타수 (AB): PA - BB - HBP (Assuming sac flies/bunts are not counted or tracked)
            const AB = PA - p['볼넷'] - p['사구'];
            // Total Bases (TB): 1B + 2B*2 + 3B*3 + HR*4. Singles (1B) = H - 2B - 3B - HR
            const Singles = p['안타'] - p['2루타'] - p['3루타'] - p['홈런'];
            const TB = Singles + (p['2루타'] * 2) + (p['3루타'] * 3) + (p['홈런'] * 4);
            
            // Innings Pitched (IP): User defined '소화타자' as IP * 3
            const TBF_x3 = p['소화타자'];
            const IP = TBF_x3 / 3 || 0;
            p['이닝'] = IP; // Store calculated IP for display and ranking

            // Required Standards
            const RPA = globalSettings.leagueGames * 2.5; // Required Plate Appearances
            const RIP = globalSettings.leagueGames * 0.2; // Required Innings Pitched (IP)

            // Qualification Check
            p['is_hitter_qualified'] = PA >= RPA;
            p['is_pitcher_qualified'] = IP >= RIP;

            // 2. Hitter Calculations
            p['타율'] = (AB > 0) ? p['안타'] / AB : 0;
            p['출루율'] = (PA > 0) ? (p['안타'] + p['볼넷'] + p['사구']) / PA : 0;
            p['장타율'] = (AB > 0) ? TB / AB : 0;
            p['OPS'] = p['출루율'] + p['장타율'];
            p['도루 성공률'] = (p['도루'] + p['도루실패'] > 0) ? p['도루'] / (p['도루'] + p['도루실패']) : 0;
            p['lsop'] = p['장타율'] - p['타율'];
            p['피삼진율'] = (PA > 0) ? p['피삼진'] / PA : 0;
            p['BB%(타자)'] = (PA > 0) ? p['볼넷'] / PA : 0;

            // 3. Pitcher Calculations
            p['평균자책'] = (IP > 0) ? (p['자책점'] * 9) / IP : 0;
            p['승률'] = (p['승'] + p['패'] > 0) ? p['승'] / (p['승'] + p['패']) : 0;
            p['피안타율'] = (AB > 0) ? p['피안타'] / AB : 0; // AB or PA is better denominator for rate stats
            p['탈삼진율'] = (IP > 0) ? p['탈삼진'] * 9 / IP : 0;
            p['WHIP'] = (IP > 0) ? (p['피볼넷'] + p['피안타']) / IP : 0;
            p['BB%(투수)'] = (TBF_x3 > 0) ? p['피볼넷'] / TBF_x3 : 0;
            p['9이닝당 탈삼진'] = (IP > 0) ? p['탈삼진'] * 9 / IP : 0;
            p['9이닝당 볼넷'] = (IP > 0) ? p['피볼넷'] * 9 / IP : 0;
            
            // Format all calculated stats
            p['타율'] = formatStat(p['타율']);
            p['출루율'] = formatStat(p['출루율']);
            p['장타율'] = formatStat(p['장타율']);
            p['OPS'] = formatStat(p['OPS']);
            p['도루 성공률'] = formatStat(p['도루 성공률']);
            p['lsop'] = formatStat(p['lsop']);
            p['피삼진율'] = formatStat(p['피삼진율'], true);
            p['BB%(타자)'] = formatStat(p['BB%(타자)'], true);
            
            p['평균자책'] = formatStat(p['평균자책']);
            p['승률'] = formatStat(p['승률']);
            p['피안타율'] = formatStat(p['피안타율']);
            p['탈삼진율'] = formatStat(p['탈삼진율']);
            p['WHIP'] = formatStat(p['WHIP']);
            p['BB%(투수)'] = formatStat(p['BB%(투수)'], true);
            p['9이닝당 탈삼진'] = formatStat(p['9이닝당 탈삼진']);
            p['9이닝당 볼넷'] = formatStat(p['9이닝당 볼넷']);
            p['이닝'] = formatStat(p['이닝']); // Format IP for display
            
            return p;
        };

        // --- Firebase Initialization and Auth ---
        window.initFirebase = async () => {
            if (!firebaseConfig) {
                console.error("Firebase configuration is missing.");
                document.getElementById('status-message').textContent = "오류: Firebase 설정 누락.";
                return;
            }
            try {
                app = initializeApp(firebaseConfig);
                db = getFirestore(app);
                auth = getAuth(app);

                if (initialAuthToken) {
                    await signInWithCustomToken(auth, initialAuthToken);
                } else {
                    await signInAnonymously(auth);
                }
                
                userId = auth.currentUser?.uid || crypto.randomUUID();
                isAuthReady = true;
                
                document.getElementById('user-id-display').textContent = `사용자 ID: ${userId}`;
                document.getElementById('status-message').textContent = "실시간 기록 트래커 준비 완료.";

                startRecordListener();
                startSettingsListener(); // Load settings first
            } catch (error) {
                console.error("Firebase Auth or Init Error:", error);
                document.getElementById('status-message').textContent = "인증/초기화 오류: " + error.message;
            }
        };

        // --- Firestore Settings Operations ---
        const getSettingsDocRef = () => {
            // Global public data location for settings
            return doc(db, `/artifacts/${appId}/public/data/global_settings`, 'league_info');
        };
        
        const saveLeagueGames = async (games) => {
            if (!db) return;
            const numGames = Number(games) || 0;
            
            try {
                await setDoc(getSettingsDocRef(), { leagueGames: numGames }, { merge: true });
                document.getElementById('status-message').textContent = `리그 경기수(${numGames}경기)가 저장되었습니다.`;
            } catch (e) {
                console.error("Error saving settings: ", e);
                document.getElementById('status-message').textContent = "설정 저장 중 오류 발생.";
            }
        };
        
        const startSettingsListener = () => {
            if (!isAuthReady) return;
            onSnapshot(getSettingsDocRef(), (docSnapshot) => {
                if (docSnapshot.exists()) {
                    globalSettings = { ...globalSettings, ...docSnapshot.data() };
                } else {
                    // Set default if not exists
                    saveLeagueGames(globalSettings.leagueGames); 
                }
                document.getElementById('league-games-input').value = globalSettings.leagueGames;
                document.getElementById('league-rpa').textContent = formatStat(globalSettings.leagueGames * 2.5, false);
                document.getElementById('league-rip').textContent = formatStat(globalSettings.leagueGames * 0.2, false);
                
                // Recalculate and re-render all players after settings change
                if(playersData.length > 0) {
                    playersData = playersData.map(p => calculateStats(p));
                    renderPlayerTable();
                    renderRankings();
                }
            }, (error) => {
                console.error("Firestore Settings Listener Error:", error);
            });
        };

        // --- Firestore Player Operations ---
        const getCollectionRef = () => {
            const collectionPath = `/artifacts/${appId}/public/data/baseball_records`;
            return collection(db, collectionPath);
        };

        const startRecordListener = () => {
            if (!isAuthReady) return;
            const q = query(getCollectionRef());

            onSnapshot(q, (snapshot) => {
                const updatedPlayers = [];
                snapshot.forEach((doc) => {
                    const data = doc.data();
                    const calculatedData = calculateStats(data); // Recalculate all stats on every update
                    updatedPlayers.push({ id: doc.id, ...calculatedData });
                });
                
                playersData = updatedPlayers.sort((a, b) => a['이름'].localeCompare(b['이름']));
                renderPlayerList();
                renderPlayerTable();
                renderRankings(); // Update rankings
            }, (error) => {
                console.error("Firestore Listener Error:", error);
                document.getElementById('status-message').textContent = "데이터 로딩 오류 발생.";
            });
        };

        const savePlayerRecord = async (player) => {
            if (!db) return;
            const dataToSave = {};
            Object.keys(player).forEach(key => {
                if (PLAYER_FIELDS[key] && (PLAYER_FIELDS[key].type === 'number' || PLAYER_FIELDS[key].type === 'string')) {
                    dataToSave[key] = player[key] || (PLAYER_FIELDS[key].type === 'number' ? 0 : '');
                }
            });

            try {
                const docRef = player.id ? doc(db, getCollectionRef().path, player.id) : doc(getCollectionRef());
                await setDoc(docRef, dataToSave, { merge: true });
                document.getElementById('status-message').textContent = `${player['이름']} 선수의 기록이 실시간 저장되었습니다.`;
                document.getElementById('edit-form').classList.add('hidden');
                document.getElementById('player-list-container').classList.remove('hidden');
            } catch (e) {
                console.error("Error saving document: ", e);
                document.getElementById('status-message').textContent = "기록 저장 중 오류 발생.";
            }
        };
        
        const deletePlayerRecord = async (playerId, playerName) => {
            if (!db) return;
            const docRef = doc(db, getCollectionRef().path, playerId);
            try {
                await deleteDoc(docRef);
                document.getElementById('status-message').textContent = `${playerName} 선수의 기록이 삭제되었습니다.`;
            } catch (e) {
                console.error("Error deleting document: ", e);
                document.getElementById('status-message').textContent = "기록 삭제 중 오류 발생.";
            }
        };

        // --- UI Rendering and Handlers ---
        let currentPlayerId = null;

        window.openEditForm = (playerId = null) => {
            // ... (Form opening logic remains similar)
            const form = document.getElementById('record-editor');
            currentPlayerId = playerId;
            
            let player = {};
            if (playerId) {
                player = playersData.find(p => p.id === playerId) || {};
                document.getElementById('form-title').textContent = `${player['이름']} 선수 기록 수정`;
            } else {
                Object.keys(PLAYER_FIELDS).forEach(key => {
                    player[key] = PLAYER_FIELDS[key].type === 'number' ? 0 : '';
                });
                document.getElementById('form-title').textContent = '새 선수 기록 추가';
            }
            
            Object.keys(PLAYER_FIELDS).filter(key => PLAYER_FIELDS[key].type !== 'calculated').forEach(key => {
                const input = form.querySelector(`[name="${key}"]`);
                if (input) {
                    input.value = player[key] !== undefined ? player[key] : (PLAYER_FIELDS[key].type === 'number' ? 0 : '');
                }
            });
            
            document.getElementById('edit-form').classList.remove('hidden');
            document.getElementById('player-list-container').classList.add('hidden');
        };

        window.handleFormSubmit = (event) => {
            event.preventDefault();
            const form = event.target;
            const newPlayer = { id: currentPlayerId };

            Object.keys(PLAYER_FIELDS).filter(key => PLAYER_FIELDS[key].type !== 'calculated').forEach(key => {
                const input = form.querySelector(`[name="${key}"]`);
                if (input) {
                    newPlayer[key] = PLAYER_FIELDS[key].type === 'number' ? Number(input.value) : input.value;
                }
            });
            
            if (!newPlayer['이름']) {
                document.getElementById('status-message').textContent = "선수 이름은 필수 입력 항목입니다.";
                return;
            }

            savePlayerRecord(newPlayer);
        };
        
        window.saveLeagueSettings = () => {
            const games = document.getElementById('league-games-input').value;
            saveLeagueGames(games);
        };
        
        // --- Chart/Detail View Implementation ---
        let chartInstance = null;
        window.showPlayerDetail = (playerId) => {
            const player = playersData.find(p => p.id === playerId);
            if (!player) return;

            document.getElementById('chart-player-name').textContent = player['이름'];
            document.getElementById('chart-modal').classList.remove('hidden');
            
            const H = Number(player['안타']) || 0;
            const B2 = Number(player['2루타']) || 0;
            const B3 = Number(player['3루타']) || 0;
            const HR = Number(player['홈런']) || 0;
            const Single = H - B2 - B3 - HR;

            const data = {
                labels: ['단타 (1B)', '2루타 (2B)', '3루타 (3B)', '홈런 (HR)'],
                datasets: [{
                    label: '안타 종류 비율',
                    data: [Single, B2, B3, HR],
                    backgroundColor: ['#4CAF50', '#2196F3', '#FF9800', '#F44336'],
                    hoverOffset: 4
                }]
            };

            const config = {
                type: 'pie',
                data: data,
                options: {
                    responsive: true,
                    plugins: {
                        legend: { position: 'top' },
                        title: { display: true, text: '안타 종류 분포' },
                        tooltip: { callbacks: {
                            label: (context) => {
                                const total = context.dataset.data.reduce((a, b) => a + b, 0);
                                const value = context.parsed;
                                const percentage = total > 0 ? ((value / total) * 100).toFixed(1) + '%' : '0%';
                                return `${context.label}: ${value} (${percentage})`;
                            }
                        }}
                    }
                }
            };
            
            const chartCanvas = document.getElementById('hit-distribution-chart');
            if (chartInstance) {
                chartInstance.destroy(); // Destroy previous instance
            }
            chartInstance = new Chart(chartCanvas, config);
        };

        window.closeChartModal = () => {
            document.getElementById('chart-modal').classList.add('hidden');
            if (chartInstance) {
                chartInstance.destroy();
                chartInstance = null;
            }
        };


        // --- Ranking Implementation ---
        const RANKING_FIELDS = {
            hitter: [
                '타율', '홈런', '타점', '득점', '볼넷', '도루', 'OPS', '피삼진'
            ],
            pitcher: [
                '승', '평균자책', '탈삼진', 'WHIP', '세이브', '이닝'
            ]
        };

        const renderRankings = () => {
            const rankContainer = document.getElementById('rankings-container');
            rankContainer.innerHTML = '';

            const qualifiedHitterData = playersData.filter(p => p.is_hitter_qualified);
            const qualifiedPitcherData = playersData.filter(p => p.is_pitcher_qualified);

            const renderCategory = (category, isHitter) => {
                const field = PLAYER_FIELDS[category];
                const data = isHitter ? qualifiedHitterData : qualifiedPitcherData;
                
                // Determine sort direction (desc=higher is better, asc=lower is better)
                const sortDir = field.sort === 'asc' ? 1 : -1; 
                
                const sorted = [...data]
                    .sort((a, b) => {
                        // Use raw number for correct sorting
                        const valA = getRawValue(a[category]);
                        const valB = getRawValue(b[category]);
                        return sortDir * (valA - valB);
                    })
                    .slice(0, 5); // Take top 5

                let listHtml = sorted.map((player, index) => {
                    const value = player[category];
                    return `
                        <li class="flex justify-between items-center p-2 text-sm border-b last:border-b-0">
                            <span class="font-bold text-gray-700">${index + 1}. ${player['이름']}</span>
                            <span class="font-mono text-lg ${field.sort === 'asc' ? 'text-red-500' : 'text-blue-600'}">${value}</span>
                        </li>
                    `;
                }).join('');

                const container = document.createElement('div');
                container.className = 'w-full sm:w-1/2 lg:w-1/3 p-2';
                container.innerHTML = `
                    <div class="bg-white rounded-lg shadow p-4 h-full">
                        <h4 class="font-bold text-base mb-2 border-b pb-1 text-gray-800">${field.label} TOP 5 (${isHitter ? '타자' : '투수'} 규정기록)</h4>
                        <ul class="divide-y divide-gray-100">${listHtml || '<li class="text-xs text-gray-500">규정 기록 충족 선수 없음</li>'}</ul>
                    </div>
                `;
                return container;
            };

            // Hitter Rankings
            RANKING_FIELDS.hitter.forEach(category => {
                rankContainer.appendChild(renderCategory(category, true));
            });
            // Pitcher Rankings
            RANKING_FIELDS.pitcher.forEach(category => {
                rankContainer.appendChild(renderCategory(category, false));
            });
        };
        
        // --- Remaining UI Rendering Functions (Same as before) ---
        
        const renderPlayerList = () => {
            // ... (Player list rendering remains similar)
            const listContainer = document.getElementById('player-list');
            listContainer.innerHTML = '';
            
            if (playersData.length === 0) {
                listContainer.innerHTML = '<p class="text-center text-gray-500 py-4">등록된 선수가 없습니다. 새 선수를 추가해주세요.</p>';
                return;
            }

            playersData.forEach(player => {
                const li = document.createElement('li');
                li.className = 'flex justify-between items-center p-3 mb-2 bg-white rounded-lg shadow-sm border border-gray-100 transition hover:bg-green-50';
                li.innerHTML = `
                    <span class="text-lg font-semibold text-gray-800">${player['이름']}</span>
                    <div class="flex space-x-2">
                        <button onclick="showPlayerDetail('${player.id}')" class="px-3 py-1 text-sm bg-purple-500 text-white rounded-full hover:bg-purple-600 transition">안타 비율</button>
                        <button onclick="openEditForm('${player.id}')" class="px-3 py-1 text-sm bg-blue-500 text-white rounded-full hover:bg-blue-600 transition">수정</button>
                        <button onclick="confirmDelete('${player.id}', '${player['이름']}')" class="px-3 py-1 text-sm bg-red-500 text-white rounded-full hover:bg-red-600 transition">삭제</button>
                    </div>
                `;
                listContainer.appendChild(li);
            });
        };
        
        window.confirmDelete = (playerId, playerName) => {
            document.getElementById('delete-player-name').textContent = playerName;
            document.getElementById('confirmation-modal').classList.remove('hidden');
            document.getElementById('confirm-delete-button').onclick = () => {
                deletePlayerRecord(playerId, playerName);
                cancelDelete(); 
            };
        };

        window.cancelDelete = () => {
            document.getElementById('confirmation-modal').classList.add('hidden');
        };

        let currentView = 'hitter';

        window.switchView = (view) => {
            currentView = view;
            document.querySelectorAll('.tab-btn').forEach(btn => btn.classList.remove('active'));
            document.querySelector(`.tab-btn[data-view="${view}"]`).classList.add('active');
            renderPlayerTable();
        };

        const renderPlayerTable = () => {
            const tableBody = document.getElementById('stats-table-body');
            const tableHead = document.getElementById('stats-table-head');
            tableBody.innerHTML = '';
            tableHead.innerHTML = '';
            
            const groupKey = currentView === 'hitter' ? 'hitter' : 'pitcher';
            const qualifierKey = currentView === 'hitter' ? 'is_hitter_qualified' : 'is_pitcher_qualified';
            
            const baseFields = ['이름', '포지션'];
            const inputFields = Object.keys(PLAYER_FIELDS).filter(key => PLAYER_FIELDS[key].group.startsWith(groupKey + '_input'));
            const outputFields = Object.keys(PLAYER_FIELDS).filter(key => PLAYER_FIELDS[key].group.startsWith(groupKey + '_output'));
            const displayFields = [...baseFields, ...inputFields, ...outputFields].filter(key => PLAYER_FIELDS[key] || key === '이름' || key === '포지션');

            // 2. Render Table Header
            let headerHtml = '<tr>';
            displayFields.forEach(key => {
                const field = PLAYER_FIELDS[key] || { label: key };
                let colClass = field.group === 'hitter_output' || field.group === 'pitcher_output' ? 'bg-green-100 text-green-700' : 'bg-gray-100 text-gray-700';
                if (key === '이름' || key === '포지션') colClass = 'bg-blue-100 text-blue-700 sticky left-0 z-10';
                
                headerHtml += `<th class="p-3 text-xs font-bold uppercase tracking-wider text-left border-b ${colClass}">${field.label}</th>`;
            });
            headerHtml += '</tr>';
            tableHead.innerHTML = headerHtml;

            // 3. Render Table Body
            playersData.forEach(player => {
                let rowHtml = '<tr>';
                displayFields.forEach(key => {
                    const value = player[key] || (PLAYER_FIELDS[key] && PLAYER_FIELDS[key].type === 'number' ? 0 : '-');
                    const isCalculated = PLAYER_FIELDS[key] && PLAYER_FIELDS[key].type === 'calculated';
                    const isSticky = key === '이름' || key === '포지션';
                    
                    let cellClass = `p-3 whitespace-nowrap text-sm ${isCalculated ? 'font-medium text-green-600 bg-green-50' : 'text-gray-900'} ${isSticky ? 'sticky left-0 z-10 bg-blue-50 font-bold' : ''}`;
                    
                    let content = value;
                    if (key === '이름') {
                        // Make name clickable for detail view
                        content = `<button onclick="showPlayerDetail('${player.id}')" class="hover:underline font-bold">${value} ${player[qualifierKey] ? '<span class="text-green-500 text-xs">(규정)</span>' : ''}</button>`;
                    }
                    
                    rowHtml += `<td class="${cellClass}">${content}</td>`;
                });
                rowHtml += '</tr>';
                tableBody.innerHTML += rowHtml;
            });
        };

        window.addEventListener('load', initFirebase);
    </script>
</head>
<body class="bg-gray-50 min-h-screen">
    <div class="max-w-4xl mx-auto p-4 sm:p-6 lg:p-8">
        <header class="bg-white shadow-md rounded-xl p-4 mb-6">
            <h1 class="text-3xl font-extrabold text-gray-900 mb-2">⚾ 사회인야구 기록 트래커</h1>
            <p id="status-message" class="text-sm text-gray-600 mb-2">프로그램을 초기화하는 중...</p>
            <p id="user-id-display" class="text-xs text-blue-500 truncate"></p>
            
            <!-- League Settings -->
            <div class="mt-4 p-3 border rounded-lg bg-indigo-50 flex flex-col sm:flex-row items-start sm:items-center justify-between">
                <div class="flex-grow mb-3 sm:mb-0">
                    <label for="league-games-input" class="block text-sm font-bold text-indigo-700 mb-1">
                        리그 경기수 설정
                    </label>
                    <div class="flex items-center">
                        <input type="number" id="league-games-input" min="1" value="40" class="w-20 rounded-l-md border-gray-300 shadow-sm p-2 text-sm border focus:ring-indigo-500 focus:border-indigo-500">
                        <span class="p-2 bg-white border border-l-0 rounded-r-md text-sm text-gray-600">경기</span>
                        <button onclick="saveLeagueSettings()" class="ml-3 bg-indigo-600 hover:bg-indigo-700 text-white font-medium py-1.5 px-3 rounded-lg transition duration-200 text-sm">저장</button>
                    </div>
                </div>
                <div class="text-sm text-indigo-800 bg-indigo-100 p-2 rounded-lg">
                    <p>규정 타석 (경기수 x 2.5): <span id="league-rpa" class="font-bold">100.0</span></p>
                    <p>규정 이닝 (경기수 x 0.2): <span id="league-rip" class="font-bold">8.0</span></p>
                </div>
            </div>

            <div class="flex space-x-4 mt-4">
                <button onclick="openEditForm()" class="bg-indigo-600 hover:bg-indigo-700 text-white font-bold py-2 px-4 rounded-lg shadow-lg transition duration-200 w-full sm:w-auto">
                    + 새 선수 추가
                </button>
            </div>
        </header>
        
        <!-- TOP 5 Rankings -->
        <h2 class="text-2xl font-bold text-gray-800 mb-3 mt-8">🏆 TOP 5 랭킹 (규정 기록 충족 선수 기준)</h2>
        <div id="rankings-container" class="flex flex-wrap -m-2 mb-6">
            <!-- Rankings will be rendered here -->
        </div>

        <!-- Player List & Stats View Container -->
        <div id="player-list-container">
            <!-- Tab Navigation for Stats Table -->
            <div class="bg-white rounded-t-xl p-4 shadow-md flex border-b">
                <button class="tab-btn active px-4 py-2 text-gray-600 mr-4 transition duration-150" data-view="hitter" onclick="switchView('hitter')">
                    타자 기록 (Hitter)
                </button>
                <button class="tab-btn px-4 py-2 text-gray-600 transition duration-150" data-view="pitcher" onclick="switchView('pitcher')">
                    투수 기록 (Pitcher)
                </button>
            </div>

            <!-- Player Management List -->
            <div class="p-6 bg-white shadow-xl rounded-b-xl mb-6">
                <h2 class="text-xl font-semibold text-gray-800 mb-4">선수 관리</h2>
                <ul id="player-list">
                    <!-- Player list items will be rendered here -->
                </ul>
            </div>
            
            <!-- Statistics Table -->
            <h2 class="text-2xl font-bold text-gray-800 mb-3 mt-8">팀 전체 통계</h2>
            <div class="bg-white shadow-xl rounded-xl overflow-x-auto">
                <table class="min-w-full divide-y divide-gray-200">
                    <thead id="stats-table-head" class="bg-gray-100">
                        <!-- Table header will be rendered here -->
                    </thead>
                    <tbody id="stats-table-body" class="divide-y divide-gray-100">
                        <!-- Table body will be rendered here -->
                    </tbody>
                </table>
            </div>
        </div>

        <!-- Player Edit/Add Form (Hidden by Default) -->
        <div id="edit-form" class="hidden bg-white shadow-xl rounded-xl p-6 mb-6">
            <h2 id="form-title" class="text-2xl font-bold text-gray-800 mb-6 border-b pb-3">새 선수 기록 추가</h2>
            <form id="record-editor" onsubmit="handleFormSubmit(event)">
                
                <!-- Basic Info -->
                <div class="mb-6 p-4 border rounded-lg bg-blue-50">
                    <h3 class="font-semibold text-lg text-blue-700 mb-3">기본 정보 (필수)</h3>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                        <div class="col-span-1">
                            <label for="name" class="block text-sm font-medium text-gray-700">이름</label>
                            <input type="text" name="이름" required class="mt-1 block w-full rounded-md border-gray-300 shadow-sm p-2.5 border">
                        </div>
                        <div class="col-span-1">
                            <label for="position" class="block text-sm font-medium text-gray-700">포지션 (예: C, SS, P, OF)</label>
                            <input type="text" name="포지션" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm p-2.5 border">
                        </div>
                    </div>
                </div>

                <!-- Hitter Stats Input -->
                <div class="mb-6 p-4 border rounded-lg bg-yellow-50">
                    <h3 class="font-semibold text-lg text-yellow-700 mb-3">타자 기록 (Input)</h3>
                    <div class="grid grid-cols-2 sm:grid-cols-4 gap-4">
                        <!-- Input fields for Hitter -->
                        <div class="col-span-1"><label class="block text-sm text-gray-700">타석(PA)</label><input type="number" name="타석" min="0" class="input-field"></div>
                        <div class="col-span-1"><label class="block text-sm text-gray-700">안타(H)</label><input type="number" name="안타" min="0" class="input-field"></div>
                        <div class="col-span-1"><label class="block text-sm text-gray-700">2루타(2B)</label><input type="number" name="2루타" min="0" class="input-field"></div>
                        <div class="col-span-1"><label class="block text-sm text-gray-700">3루타(3B)</label><input type="number" name="3루타" min="0" class="input-field"></div>
                        
                        <div class="col-span-1"><label class="block text-sm text-gray-700">홈런(HR)</label><input type="number" name="홈런" min="0" class="input-field"></div>
                        <div class="col-span-1"><label class="block text-sm text-gray-700">타점(RBI)</label><input type="number" name="타점" min="0" class="input-field"></div>
                        <div class="col-span-1"><label class="block text-sm text-gray-700">득점(R)</label><input type="number" name="득점" min="0" class="input-field"></div>
                        <div class="col-span-1"><label class="block text-sm text-gray-700">피삼진(K)</label><input type="number" name="피삼진" min="0" class="input-field"></div>

                        <div class="col-span-1"><label class="block text-sm text-gray-700">볼넷(BB)</label><input type="number" name="볼넷" min="0" class="input-field"></div>
                        <div class="col-span-1"><label class="block text-sm text-gray-700">사구(HBP)</label><input type="number" name="사구" min="0" class="input-field"></div>
                        <div class="col-span-1"><label class="block text-sm text-gray-700">도루(SB)</label><input type="number" name="도루" min="0" class="input-field"></div>
                        <div class="col-span-1"><label class="block text-sm text-gray-700">도루실패(CS)</label><input type="number" name="도루실패" min="0" class="input-field"></div>
                        
                        <div class="col-span-1"><label class="block text-sm text-gray-700">실책(E)</label><input type="number" name="실책" min="0" class="input-field"></div>
                        <div class="col-span-1"><label class="block text-sm text-gray-700">병살타(GDP)</label><input type="number" name="병살타" min="0" class="input-field"></div>
                    </div>
                </div>

                <!-- Pitcher Stats Input -->
                <div class="mb-6 p-4 border rounded-lg bg-green-50">
                    <h3 class="font-semibold text-lg text-green-700 mb-3">투수 기록 (Input)</h3>
                    <p class="text-xs text-gray-600 mb-3">* '소화이닝(x3)'은 소화이닝(IP)에 3을 곱한 값으로 입력해주세요 (예: 6.2이닝 $\rightarrow$ 20)</p>
                    <div class="grid grid-cols-2 sm:grid-cols-4 gap-4">
                        <!-- Input fields for Pitcher -->
                        <div class="col-span-1"><label class="block text-sm text-gray-700">경기(G)</label><input type="number" name="경기(투수)" min="0" class="input-field"></div>
                        <div class="col-span-1"><label class="block text-sm text-gray-700">승(W)</label><input type="number" name="승" min="0" class="input-field"></div>
                        <div class="col-span-1"><label class="block text-sm text-gray-700">패(L)</label><input type="number" name="패" min="0" class="input-field"></div>
                        <div class="col-span-1"><label class="block text-sm text-gray-700">세이브(SV)</label><input type="number" name="세이브" min="0" class="input-field"></div>
                        
                        <div class="col-span-1"><label class="block text-sm text-gray-700">홀드(HLD)</label><input type="number" name="홀드" min="0" class="input-field"></div>
                        <div class="col-span-1"><label class="block text-sm text-gray-700">자책점(ER)</label><input type="number" name="자책점" min="0" class="input-field"></div>
                        <div class="col-span-1"><label class="block text-sm text-gray-700">실점(R)</label><input type="number" name="실점" min="0" class="input-field"></div>
                        <div class="col-span-1"><label class="block text-sm text-gray-700">소화이닝(x3)</label><input type="number" name="소화타자" min="0" class="input-field"></div>
                        
                        <div class="col-span-1"><label class="block text-sm text-gray-700">피안타(H)</label><input type="number" name="피안타" min="0" class="input-field"></div>
                        <div class="col-span-1"><label class="block text-sm text-gray-700">피홈런(HR)</label><input type="number" name="피홈런" min="0" class="input-field"></div>
                        <div class="col-span-1"><label class="block text-sm text-gray-700">피볼넷(BB)</label><input type="number" name="피볼넷" min="0" class="input-field"></div>
                        <div class="col-span-1"><label class="block text-sm text-gray-700">피사구(HBP)</label><input type="number" name="피사구" min="0" class="input-field"></div>
                        
                        <div class="col-span-1"><label class="block text-sm text-gray-700">탈삼진(K)</label><input type="number" name="탈삼진" min="0" class="input-field"></div>
                        <div class="col-span-1"><label class="block text-sm text-gray-700">QS(Quality Start)</label><input type="number" name="QS" min="0" class="input-field"></div>
                    </div>
                </div>

                <div class="flex justify-end space-x-3 mt-6">
                    <button type="button" onclick="document.getElementById('edit-form').classList.add('hidden'); document.getElementById('player-list-container').classList.remove('hidden');" class="bg-gray-300 hover:bg-gray-400 text-gray-800 font-bold py-2 px-4 rounded-lg transition duration-200">
                        취소
                    </button>
                    <button type="submit" class="bg-green-600 hover:bg-green-700 text-white font-bold py-2 px-6 rounded-lg shadow-lg transition duration-200">
                        저장 및 계산
                    </button>
                </div>
            </form>
            <style>
                .input-field {
                    @apply mt-1 block w-full rounded-md border-gray-300 shadow-sm p-2.5 border;
                }
            </style>
        </div>
        
        <!-- Confirmation Modal for Deletion -->
        <div id="confirmation-modal" class="hidden fixed inset-0 bg-gray-600 bg-opacity-75 flex items-center justify-center z-50">
            <div class="bg-white rounded-lg shadow-2xl p-6 w-96 max-w-full">
                <h3 class="text-xl font-bold text-red-600 mb-4">기록 삭제 확인</h3>
                <p class="text-gray-700 mb-6">
                    <span id="delete-player-name" class="font-bold text-gray-900"></span> 선수의 모든 기록을 영구적으로 삭제하시겠습니까? 이 작업은 되돌릴 수 없습니다.
                </p>
                <div class="flex justify-end space-x-3">
                    <button id="cancel-delete-button" onclick="cancelDelete()" class="bg-gray-200 hover:bg-gray-300 text-gray-800 font-medium py-2 px-4 rounded-lg transition">취소</button>
                    <button id="confirm-delete-button" class="bg-red-600 hover:bg-red-700 text-white font-bold py-2 px-4 rounded-lg transition">삭제</button>
                </div>
            </div>
        </div>
        
        <!-- Player Detail Chart Modal -->
        <div id="chart-modal" class="hidden fixed inset-0 bg-gray-600 bg-opacity-75 flex items-center justify-center z-50 p-4">
            <div class="bg-white rounded-lg shadow-2xl p-6 w-full max-w-lg">
                <div class="flex justify-between items-center mb-4 border-b pb-3">
                    <h3 class="text-xl font-bold text-gray-800">
                        <span id="chart-player-name">선수</span>의 안타 종류 비율
                    </h3>
                    <button onclick="closeChartModal()" class="text-gray-500 hover:text-gray-800 text-2xl font-bold">&times;</button>
                </div>
                <div class="relative h-80 w-full">
                    <canvas id="hit-distribution-chart"></canvas>
                </div>
                <div class="mt-6 flex justify-end">
                    <button onclick="closeChartModal()" class="bg-indigo-600 hover:bg-indigo-700 text-white font-bold py-2 px-4 rounded-lg transition">닫기</button>
                </div>
            </div>
        </div>

    </div>
</body>
</html>

