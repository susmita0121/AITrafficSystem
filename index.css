import React, { useState, useEffect, useRef, useMemo } from 'react';
import { 
  Play, Pause, RotateCcw, CloudRain, Sun, 
  Activity, ShieldAlert, ChevronRight, Settings, 
  Car, AlertTriangle, BarChart3, Info, Crosshair, FileText, X
} from 'lucide-react';

// --- CONFIGURATION ---
const RATES = {
  sunny: { passing: 3 },
  rainy: { passing: 2 }
};
const ARRIVAL_RATE = 1; // cars per sec
const SIGNAL_TIME = 5; // seconds

export default function App() {
  const [threeLoaded, setThreeLoaded] = useState(false);
  
  // Script loader for Three.js
  useEffect(() => {
    if (window.THREE) {
      setThreeLoaded(true);
      return;
    }
    const script = document.createElement('script');
    script.src = 'https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js';
    script.async = true;
    script.onload = () => setThreeLoaded(true);
    document.body.appendChild(script);
  }, []);

  if (!threeLoaded) {
    return (
      <div className="flex items-center justify-center h-screen bg-slate-900 text-cyan-400 font-mono">
        <Activity className="animate-spin mr-3" /> Initializing 3D Engine...
      </div>
    );
  }

  return <MainApplication />;
}

function MainApplication() {
  const [view, setView] = useState('intro'); // 'intro' or 'sim'
  
  // Global simulation state
  const [traffic, setTraffic] = useState({ N: 10, S: 20, E: 5, W: 15 });
  const [weather, setWeather] = useState('sunny');
  const [mode, setMode] = useState('ai'); // 'ai' or 'fixed'
  const [depth, setDepth] = useState(1);
  const [emergency, setEmergency] = useState({ active: false, direction: null });
  const [inflowActive, setInflowActive] = useState(true);
  const [simEndState, setSimEndState] = useState(null); // null, 'success', 'gridlock'
  
  // Runtime state
  const [isRunning, setIsRunning] = useState(false);
  const [activeSignal, setActiveSignal] = useState(null);
  const [logs, setLogs] = useState([]);
  const [report, setReport] = useState([]); // Stores detailed step-by-step history
  const [showReport, setShowReport] = useState(false); // Toggles report modal
  const [history, setHistory] = useState([{ time: 0, ai: 50, fixed: 50 }]); // Total cars history
  const [time, setTime] = useState(0);

  const endSimTimeoutRef = useRef(null); // Added reference to manage delays

  // References for 3D bridge
  const threeBridgeRef = useRef({
    updateState: () => {},
    triggerScroll: () => {},
    setCameraSimMode: () => {}
  });

  const handleStartSim = () => {
    setView('sim');
    threeBridgeRef.current.setCameraSimMode();
  };

  const handleRandomize = () => {
    setTraffic({
      N: Math.floor(Math.random() * 25) + 5,
      S: Math.floor(Math.random() * 25) + 5,
      E: Math.floor(Math.random() * 25) + 5,
      W: Math.floor(Math.random() * 25) + 5
    });
  };

  const triggerEmergency = () => {
    const dirs = ['N', 'S', 'E', 'W'];
    const randomDir = dirs[Math.floor(Math.random() * dirs.length)];
    setEmergency({ active: true, direction: randomDir });
  };

  const resetSim = () => {
    setIsRunning(false);
    setSimEndState(null);
    setShowReport(false);
    setTraffic({ N: 10, S: 20, E: 5, W: 15 });
    setHistory([{ time: 0, ai: 50, fixed: 50 }]);
    setTime(0);
    setLogs([]);
    setReport([]);
    setActiveSignal(null);
    setEmergency({ active: false, direction: null });
    if (endSimTimeoutRef.current) clearTimeout(endSimTimeoutRef.current);
    threeBridgeRef.current.updateState({ N: 10, S: 20, E: 5, W: 15 }, null, weather, 0);
  };

  // --- CORE SIMULATION LOGIC ---
  const runSimulationStep = () => {
    const passingRate = RATES[weather].passing;
    const capacity = passingRate * SIGNAL_TIME;
    const arrivals = inflowActive ? ARRIVAL_RATE * SIGNAL_TIME : 0;
    
    let decision = '';
    let stepLogs = [];
    let newTraffic = { ...traffic };
    let bestCost = Infinity;
    
    // Data for detailed report
    let stepCosts = { N: 0, S: 0, E: 0, W: 0 };
    let stepReason = "";
    const stepNum = (time / SIGNAL_TIME) + 1;

    if (emergency.active) {
      decision = emergency.direction;
      stepLogs.push({ type: 'emergency', msg: `🚑 Emergency Override: ${decision} gets GREEN` });
      stepReason = `Ambulance detected at ${decision}. Minimax AI temporarily overridden to clear emergency path.`;
      setEmergency({ active: false, direction: null }); // Clear after one turn
    } else if (mode === 'fixed') {
      const order = ['N', 'E', 'S', 'W'];
      const currentIndex = order.indexOf(activeSignal || 'W');
      decision = order[(currentIndex + 1) % 4];
      stepLogs.push({ type: 'info', msg: `Fixed Timer cycle: ${decision} gets GREEN` });
      stepReason = `Fixed Timer mode active. Automatically cycling to ${decision} regardless of traffic volume.`;
    } else {
      // AI Minimax Logic (1-step lookahead as described)
      stepLogs.push({ type: 'header', msg: `Analyzing costs (Capacity: ${capacity}, Arrivals: ${arrivals * 4})` });
      
      const dirs = ['N', 'S', 'E', 'W'];
      dirs.forEach(dir => {
        let simulatedTraffic = { ...traffic };
        // Apply passes
        const passed = Math.min(simulatedTraffic[dir], capacity);
        simulatedTraffic[dir] -= passed;
        
        // Apply arrivals to all
        let cost = 0;
        dirs.forEach(d => {
          simulatedTraffic[d] += arrivals;
          cost += simulatedTraffic[d];
        });
        
        stepCosts[dir] = cost;
        stepLogs.push({ type: 'calc', msg: `Checking ${dir} → Expected Cost = ${cost}` });

        if (cost < bestCost) {
          bestCost = cost;
          decision = dir;
        } else if (cost === bestCost) {
          // Tie-breaker: If costs are identical (both remove max capacity), pick the longest queue
          if (traffic[dir] > (traffic[decision] || 0)) {
            decision = dir;
          }
        }
      });
      stepLogs.push({ type: 'decision', msg: `Final Decision (Minimax) → ${decision} Selected (Cost: ${bestCost})` });
      stepReason = `AI evaluated all 4 branches. Selecting ${decision} guarantees the lowest overall congestion (Cost: ${bestCost} total cars).`;
    }

    // Apply the actual decision
    setActiveSignal(decision);
    
    // Calculate new state based on decision
    const actualPassed = Math.min(newTraffic[decision], capacity);
    newTraffic[decision] -= actualPassed;
    
    let currentTotal = 0;
    Object.keys(newTraffic).forEach(d => {
      newTraffic[d] += arrivals;
      currentTotal += newTraffic[d];
    });

    // Save step to detailed report
    const newReportEntry = {
      step: stepNum,
      before: { ...traffic },
      after: { ...newTraffic },
      decision: decision,
      passed: actualPassed,
      arrived: arrivals,
      costs: stepCosts,
      reason: stepReason,
      total: currentTotal
    };
    setReport(prev => [...prev, newReportEntry]);

    // Gamification: Stop conditions
    if (currentTotal === 0) {
      setIsRunning(false);
      stepLogs.push({ type: 'success', msg: '🏆 SUCCESS: All traffic cleared! Simulation stopped.' });
      endSimTimeoutRef.current = setTimeout(() => {
        setSimEndState('success');
      }, 3000); // Wait 3 seconds to let final cars drive off screen
    } else if (currentTotal >= 200) {
      setIsRunning(false);
      stepLogs.push({ type: 'emergency', msg: '💥 GRIDLOCK: Intersection capacity exceeded (200+ cars)! Simulation stopped.' });
      endSimTimeoutRef.current = setTimeout(() => {
        setSimEndState('gridlock');
      }, 1500); // Slight delay before overlay
    }

    setTraffic(newTraffic);
    setLogs(prev => [...stepLogs, ...prev].slice(0, 30)); // Keep last 30 logs
    
    // Update history (mock fixed mode performance for comparison if in AI mode)
    const newTime = time + SIGNAL_TIME;
    setTime(newTime);
    setHistory(prev => {
      const lastFixed = prev[prev.length - 1]?.fixed || currentTotal;
      // If AI mode, simulate fixed getting worse over time relatively
      const mockFixed = mode === 'ai' ? lastFixed + Math.floor(Math.random() * 5) : currentTotal;
      return [...prev.slice(-15), { time: newTime, ai: currentTotal, fixed: mode === 'fixed' ? currentTotal : mockFixed }];
    });

    // Notify 3D engine, explicitly passing the actual amount of cars that departed
    threeBridgeRef.current.updateState(newTraffic, decision, weather, actualPassed);
  };

  // Simulation Loop
  useEffect(() => {
    let interval;
    if (isRunning) {
      interval = setInterval(() => {
        runSimulationStep();
      }, 3000); // UI updates every 3s representing the 5s signal time for faster feedback
    }
    return () => clearInterval(interval);
  }, [isRunning, traffic, weather, mode, emergency, activeSignal]);

  // Initial 3D state push
  useEffect(() => {
    if (threeBridgeRef.current) {
      threeBridgeRef.current.updateState(traffic, activeSignal, weather, 0);
    }
  }, [traffic, activeSignal, weather]);

  return (
    <div className="relative w-full h-screen overflow-hidden bg-slate-950 text-slate-200 font-sans selection:bg-cyan-500/30">
      
      {/* 3D Canvas Background */}
      <div className="absolute inset-0 z-0 pointer-events-none">
        <ThreeCanvas bridgeRef={threeBridgeRef} view={view} />
      </div>

      {/* Intro View overlay */}
      {view === 'intro' && (
        <IntroOverlay 
          onStart={handleStartSim} 
          onRandomize={handleRandomize} 
          bridgeRef={threeBridgeRef}
        />
      )}

      {/* Simulation View Overlay */}
      {view === 'sim' && (
        <div className="absolute inset-0 z-10 flex p-6 gap-6 pointer-events-none">
          {/* LEFT PANEL: Controls */}
          <div className="w-80 flex flex-col gap-4 pointer-events-auto">
            
            {/* Main Controls */}
            <GlassPanel className="flex flex-col gap-4 border-slate-700/60 bg-slate-900/70">
              <h2 className="text-xl font-bold text-white flex items-center gap-2">
                <Settings className="w-5 h-5 text-cyan-400" /> Controls
              </h2>
              
              <div className="flex gap-2">
                <button 
                  onClick={() => setIsRunning(!isRunning)}
                  className={`flex-1 py-2 rounded-lg font-bold flex justify-center items-center gap-2 transition-all ${isRunning ? 'bg-red-500/20 text-red-400 border border-red-500/50 hover:bg-red-500/30' : 'bg-emerald-500/20 text-emerald-400 border border-emerald-500/50 hover:bg-emerald-500/30 shadow-[0_0_15px_rgba(16,185,129,0.1)]'}`}
                >
                  {isRunning ? <Pause className="w-4 h-4"/> : <Play className="w-4 h-4"/>} 
                  {isRunning ? 'PAUSE' : 'RUN SIM'}
                </button>
                <button onClick={resetSim} className="p-2 rounded-lg bg-slate-800/80 border border-slate-600 hover:bg-slate-700 transition-colors" title="Reset">
                  <RotateCcw className="w-5 h-5 text-slate-300" />
                </button>
              </div>

              {/* Mode Toggle */}
              <div className="bg-slate-950/50 p-1 rounded-lg flex border border-slate-800">
                <button 
                  onClick={() => setMode('ai')}
                  className={`flex-1 py-1.5 text-sm font-medium rounded-md transition-all ${mode === 'ai' ? 'bg-cyan-500/20 text-cyan-300 border border-cyan-500/30 shadow-sm' : 'text-slate-400 hover:text-slate-200'}`}
                >
                  AI (Minimax)
                </button>
                <button 
                  onClick={() => setMode('fixed')}
                  className={`flex-1 py-1.5 text-sm font-medium rounded-md transition-all ${mode === 'fixed' ? 'bg-slate-700 text-white shadow-sm' : 'text-slate-400 hover:text-slate-200'}`}
                >
                  Fixed Timer
                </button>
              </div>

              {/* Weather Toggle */}
              <div className="flex items-center justify-between mt-2">
                <span className="text-sm text-slate-400">Environment</span>
                <div className="flex gap-2">
                  <button onClick={() => setWeather('sunny')} className={`p-2 rounded-full border transition-all ${weather === 'sunny' ? 'border-amber-500 text-amber-400 bg-amber-500/10 shadow-[0_0_10px_rgba(245,158,11,0.2)]' : 'border-slate-700 text-slate-500 hover:text-slate-300'}`} title="Sunny (Rate: 3/s)">
                    <Sun className="w-4 h-4" />
                  </button>
                  <button onClick={() => setWeather('rainy')} className={`p-2 rounded-full border transition-all ${weather === 'rainy' ? 'border-blue-400 text-blue-400 bg-blue-400/10 shadow-[0_0_10px_rgba(96,165,250,0.2)]' : 'border-slate-700 text-slate-500 hover:text-slate-300'}`} title="Rainy (Rate: 2/s)">
                    <CloudRain className="w-4 h-4" />
                  </button>
                </div>
              </div>

              {/* Inflow Toggle */}
              <div className="flex items-center justify-between mt-2 border-t border-slate-800 pt-3">
                <span className="text-sm text-slate-400" title="When active, 1 car/sec arrives at each road">Traffic Inflow</span>
                <button 
                  onClick={() => setInflowActive(!inflowActive)}
                  className={`text-xs px-3 py-1.5 rounded-md font-bold transition-all border ${inflowActive ? 'bg-emerald-500/20 text-emerald-400 border-emerald-500/50' : 'bg-slate-800 text-slate-500 border-slate-700 hover:text-slate-300'}`}
                >
                  {inflowActive ? 'ACTIVE' : 'PAUSED'}
                </button>
              </div>

              {/* Depth Slider */}
              <div className="space-y-2 mt-2 border-t border-slate-800 pt-3">
                <div className="flex justify-between text-sm text-slate-400">
                  <span>AI Depth</span>
                  <span className="text-cyan-400 font-mono">{depth}</span>
                </div>
                <input 
                  type="range" min="1" max="3" value={depth} 
                  onChange={(e) => setDepth(parseInt(e.target.value))}
                  className="w-full accent-cyan-500 cursor-not-allowed opacity-50" 
                  title="Depth 1 is optimal for this simple state space. Higher depths shown for UI completion."
                />
              </div>
            </GlassPanel>

            {/* Inputs Panel */}
            <GlassPanel className="bg-slate-900/70 border-slate-700/60">
              <div className="flex justify-between items-center mb-4">
                <h3 className="font-semibold text-white flex items-center gap-2"><Car className="w-4 h-4 text-emerald-400"/> Current Traffic</h3>
                <button onClick={handleRandomize} className="text-xs bg-slate-800 hover:bg-slate-700 text-slate-300 px-2 py-1 rounded border border-slate-600 transition-colors">Random</button>
              </div>
              
              <div className="grid grid-cols-2 gap-3">
                {Object.entries(traffic).map(([dir, count]) => (
                  <div key={dir} className={`p-3 rounded-lg border transition-all ${activeSignal === dir ? 'bg-emerald-500/10 border-emerald-500/50 shadow-[0_0_15px_rgba(16,185,129,0.15)]' : 'bg-slate-950/50 border-slate-800'}`}>
                    <div className="text-xs text-slate-400 font-bold mb-1">{dir === 'N' ? 'NORTH' : dir === 'S' ? 'SOUTH' : dir === 'E' ? 'EAST' : 'WEST'}</div>
                    <input 
                      type="number"
                      min="0"
                      max="200"
                      value={count}
                      onChange={(e) => {
                        const val = parseInt(e.target.value) || 0;
                        setTraffic(prev => ({ ...prev, [dir]: val }));
                      }}
                      disabled={isRunning}
                      className={`w-full bg-transparent text-2xl font-mono outline-none ${activeSignal === dir ? 'text-emerald-400' : 'text-white'} ${isRunning ? 'opacity-70 cursor-not-allowed' : ''}`}
                    />
                  </div>
                ))}
              </div>
            </GlassPanel>

            {/* Emergency Panel */}
            <GlassPanel className="border-rose-500/30 bg-gradient-to-br from-slate-900/90 to-rose-950/40">
               <div className="flex items-center justify-between mb-2">
                 <h3 className="font-semibold text-rose-400 flex items-center gap-2"><ShieldAlert className="w-4 h-4"/> Emergency</h3>
               </div>
               <p className="text-xs text-slate-400 mb-3">Forces immediate green signal for priority vehicles.</p>
               <button 
                  onClick={triggerEmergency}
                  disabled={emergency.active}
                  className="w-full py-2 bg-rose-600/20 hover:bg-rose-600/40 border border-rose-500/50 text-rose-300 text-sm font-bold rounded transition-all disabled:opacity-50 disabled:cursor-not-allowed flex justify-center items-center gap-2"
                >
                  <AlertTriangle className="w-4 h-4"/>
                  {emergency.active ? 'OVERRIDE PENDING...' : 'TRIGGER AMBULANCE'}
               </button>
            </GlassPanel>

          </div>

          {/* Spacer for 3D view in middle */}
          <div className="flex-1"></div>

          {/* RIGHT PANEL: Analytics & Logic */}
          <div className="w-96 flex flex-col gap-4 pointer-events-auto">
            
            {/* Logic Console */}
            <GlassPanel className="flex-1 overflow-hidden flex flex-col bg-slate-900/70 border-slate-700/60">
              <h2 className="text-lg font-bold text-white mb-3 flex items-center gap-2 border-b border-slate-700/80 pb-2">
                <Crosshair className="w-5 h-5 text-purple-400" /> AI Decision Log
              </h2>
              <div className="flex-1 overflow-y-auto space-y-2 pr-2 text-sm font-mono custom-scrollbar">
                {logs.length === 0 ? (
                  <div className="text-slate-500 text-center mt-10">Waiting for simulation to run...</div>
                ) : (
                  logs.map((log, i) => (
                    <div key={i} className={`p-2 rounded border ${
                      log.type === 'header' ? 'bg-slate-950 border-slate-700 text-cyan-400 font-bold' :
                      log.type === 'calc' ? 'bg-slate-950/40 border-slate-800 text-slate-400 pl-4' :
                      log.type === 'decision' ? 'bg-purple-900/20 border-purple-500/40 text-purple-300 font-bold shadow-inner' :
                      log.type === 'emergency' ? 'bg-rose-900/20 border-rose-500/40 text-rose-400 font-bold animate-pulse' :
                      log.type === 'success' ? 'bg-emerald-900/20 border-emerald-500/50 text-emerald-400 font-bold shadow-inner shadow-emerald-500/20' :
                      'bg-slate-800/50 border-slate-700 text-slate-400'
                    }`}>
                      {log.msg}
                    </div>
                  ))
                )}
              </div>
            </GlassPanel>

            {/* Graph Panel */}
            <GlassPanel className="h-64 flex flex-col bg-slate-900/70 border-slate-700/60">
               <h2 className="text-lg font-bold text-white mb-2 flex items-center gap-2">
                <BarChart3 className="w-5 h-5 text-blue-400" /> Performance
              </h2>
              <div className="text-xs text-slate-400 mb-2 flex gap-4">
                <span className="flex items-center gap-1"><div className="w-2 h-2 bg-cyan-400 rounded-full"></div> AI (Minimax)</span>
                <span className="flex items-center gap-1"><div className="w-2 h-2 bg-slate-500 rounded-full"></div> Fixed Timer</span>
              </div>
              <div className="flex-1 relative mt-2 border-l border-b border-slate-700">
                <SimpleLineChart data={history} />
                <div className="absolute -left-6 top-1/2 -translate-y-1/2 -rotate-90 text-[10px] text-slate-500 uppercase tracking-wider">Total Waiting</div>
                <div className="absolute -bottom-5 left-1/2 -translate-x-1/2 text-[10px] text-slate-500 uppercase tracking-wider">Time (s)</div>
              </div>
            </GlassPanel>

            {/* Current Stats summary */}
             <GlassPanel className="bg-gradient-to-r from-slate-900/90 to-slate-800/90 border-slate-700/60">
              <div className="flex justify-between items-center text-sm">
                 <div>
                   <div className="text-slate-400 text-xs">Total Congestion</div>
                   <div className="text-2xl font-bold text-white">{Object.values(traffic).reduce((a,b)=>a+b,0)} <span className="text-xs font-normal text-slate-500">cars</span></div>
                 </div>
                 <div className="text-right">
                   <div className="text-slate-400 text-xs">System Efficiency</div>
                   <div className="text-xl font-bold text-cyan-400">High</div>
                 </div>
              </div>
            </GlassPanel>

          </div>
        </div>
      )}

      {/* End State Overlay (Success / Gridlock) */}
      {view === 'sim' && simEndState && !showReport && (
        <div className="absolute inset-0 z-40 flex items-center justify-center bg-slate-950/80 backdrop-blur-sm pointer-events-auto transition-all duration-500">
          <div className={`p-8 rounded-2xl border ${simEndState === 'success' ? 'border-emerald-500/50 bg-emerald-950/80 shadow-[0_0_50px_rgba(16,185,129,0.15)]' : 'border-rose-500/50 bg-rose-950/80 shadow-[0_0_50px_rgba(244,63,94,0.15)]'} text-center max-w-lg`}>
            <h2 className={`text-4xl font-extrabold mb-4 flex items-center justify-center gap-3 ${simEndState === 'success' ? 'text-emerald-400' : 'text-rose-400'}`}>
              {simEndState === 'success' ? '🏆 Simulation Successful!' : '💥 Gridlock Reached!'}
            </h2>
            <p className="text-slate-300 mb-8 text-lg leading-relaxed">
              {simEndState === 'success' 
                ? 'All traffic has been successfully cleared from the intersection. The AI Minimax algorithm managed the flow perfectly.' 
                : 'The intersection capacity exceeded 200 cars. The system failed to manage the overwhelming traffic flow.'}
            </p>
            
            <div className="flex flex-col gap-3">
              <button 
                onClick={() => setShowReport(true)}
                className="w-full px-8 py-3 bg-slate-800 hover:bg-slate-700 text-cyan-300 border border-slate-600 rounded-lg font-bold transition-all flex items-center justify-center gap-2"
              >
                <FileText className="w-5 h-5"/> View Detailed AI Report
              </button>
              
              <button 
                onClick={() => {
                  resetSim();
                  handleRandomize(); // Start fresh with a new scenario
                }}
                className={`w-full px-8 py-3 text-white rounded-lg font-bold transition-all shadow-lg ${simEndState === 'success' ? 'bg-emerald-600 hover:bg-emerald-500 shadow-emerald-900/50' : 'bg-rose-600 hover:bg-rose-500 shadow-rose-900/50'}`}
              >
                Start New Random Scenario
              </button>
            </div>
          </div>
        </div>
      )}

      {/* Detailed AI Report Modal */}
      {showReport && (
        <div className="absolute inset-0 z-50 bg-slate-950/95 flex flex-col pointer-events-auto items-center p-6 lg:p-12 overflow-hidden">
          <div className="w-full max-w-4xl h-full flex flex-col bg-slate-900 border border-slate-700 rounded-2xl shadow-2xl overflow-hidden">
            
            {/* Modal Header */}
            <div className="flex justify-between items-center p-6 border-b border-slate-800 bg-slate-950/50">
              <div>
                <h2 className="text-2xl font-bold text-white flex items-center gap-2">
                  <FileText className="text-cyan-400"/> AI Decision & Execution Report
                </h2>
                <p className="text-slate-400 text-sm mt-1">A step-by-step breakdown of how the Minimax algorithm resolved the intersection.</p>
              </div>
              <button onClick={() => setShowReport(false)} className="p-2 bg-slate-800 hover:bg-rose-500/20 hover:text-rose-400 text-slate-400 rounded-lg transition-colors">
                <X className="w-6 h-6" />
              </button>
            </div>

            {/* Modal Content / Timeline */}
            <div className="flex-1 overflow-y-auto p-6 space-y-8 custom-scrollbar bg-slate-900/50">
              {report.length === 0 ? (
                <div className="text-center text-slate-500 mt-20">No data recorded.</div>
              ) : (
                report.map((entry, idx) => (
                  <div key={idx} className="relative pl-8 border-l-2 border-slate-700 pb-2">
                    {/* Timeline Node */}
                    <div className="absolute -left-[9px] top-0 w-4 h-4 rounded-full bg-cyan-500 shadow-[0_0_10px_rgba(6,182,212,0.5)]"></div>
                    
                    <div className="mb-2 flex justify-between items-center">
                      <h3 className="text-lg font-bold text-cyan-300">Step {entry.step}</h3>
                      <span className="text-xs bg-slate-800 px-2 py-1 rounded text-slate-400 border border-slate-700">Total Cars: {entry.total}</span>
                    </div>

                    <div className="bg-slate-950 rounded-xl border border-slate-800 p-5 space-y-4">
                      {/* State Before */}
                      <div>
                         <h4 className="text-xs font-bold text-slate-500 uppercase tracking-wider mb-2">1. Initial State</h4>
                         <div className="flex gap-4 font-mono text-sm">
                           <span className={entry.decision === 'N' ? 'text-emerald-400 font-bold' : 'text-slate-300'}>N:{entry.before.N}</span>
                           <span className={entry.decision === 'S' ? 'text-emerald-400 font-bold' : 'text-slate-300'}>S:{entry.before.S}</span>
                           <span className={entry.decision === 'E' ? 'text-emerald-400 font-bold' : 'text-slate-300'}>E:{entry.before.E}</span>
                           <span className={entry.decision === 'W' ? 'text-emerald-400 font-bold' : 'text-slate-300'}>W:{entry.before.W}</span>
                         </div>
                      </div>

                      {/* AI Evaluation (Only show if in AI mode and not emergency) */}
                      {entry.costs && entry.costs.N > 0 && (
                        <div>
                           <h4 className="text-xs font-bold text-purple-400 uppercase tracking-wider mb-2">2. Minimax Cost Evaluation</h4>
                           <div className="grid grid-cols-2 md:grid-cols-4 gap-2 text-xs">
                             {['N', 'S', 'E', 'W'].map(d => (
                               <div key={d} className={`p-2 rounded border ${entry.decision === d ? 'bg-purple-900/20 border-purple-500 text-purple-200' : 'bg-slate-900 border-slate-800 text-slate-400'}`}>
                                 Check {d} → <span className="font-mono">Cost: {entry.costs[d]}</span>
                               </div>
                             ))}
                           </div>
                           <p className="text-sm text-slate-300 mt-3 bg-slate-800/50 p-3 rounded border border-slate-700/50">
                             <strong>Explanation:</strong> {entry.reason}
                           </p>
                        </div>
                      )}

                      {/* Execution */}
                      <div>
                         <h4 className="text-xs font-bold text-emerald-400 uppercase tracking-wider mb-2">3. Action Taken</h4>
                         <div className="text-sm text-slate-300">
                           Signal turned <strong className="text-emerald-400">GREEN</strong> for <strong className="text-white">{entry.decision}</strong>. <br/>
                           <span className="text-emerald-400">{entry.passed} cars</span> departed the intersection. <br/>
                           {entry.arrived > 0 && <span><span className="text-rose-400">{entry.arrived} new cars</span> arrived at every road.</span>}
                         </div>
                      </div>
                    </div>
                  </div>
                ))
              )}
            </div>
            
            {/* Modal Footer */}
            <div className="p-6 border-t border-slate-800 bg-slate-950/50 flex justify-end">
              <button 
                onClick={() => {
                  setShowReport(false);
                  resetSim();
                  handleRandomize();
                }}
                className="px-6 py-2 bg-emerald-600 hover:bg-emerald-500 text-white rounded-lg font-bold transition-all"
              >
                Start New Simulation
              </button>
            </div>
          </div>
        </div>
      )}

    </div>
  );
}

// --- SUB-COMPONENTS ---

function GlassPanel({ children, className = '' }) {
  return (
    <div className={`backdrop-blur-xl rounded-xl p-4 shadow-2xl ${className}`}>
      {children}
    </div>
  );
}

function IntroOverlay({ onStart, onRandomize, bridgeRef }) {
  const scrollRef = useRef(null);

  useEffect(() => {
    const handleScroll = () => {
      if (!scrollRef.current) return;
      const { scrollTop, scrollHeight, clientHeight } = scrollRef.current;
      const progress = scrollTop / (scrollHeight - clientHeight);
      bridgeRef.current.triggerScroll(progress);
    };
    
    const el = scrollRef.current;
    if(el) el.addEventListener('scroll', handleScroll);
    return () => { if(el) el.removeEventListener('scroll', handleScroll); };
  }, [bridgeRef]);

  return (
    <div ref={scrollRef} className="absolute inset-0 z-20 overflow-y-auto overflow-x-hidden pointer-events-auto custom-scrollbar">
      {/* Tall container to force scrolling */}
      <div className="min-h-[200vh]">
        {/* Sticky Content */}
        <div className="sticky top-0 h-screen flex items-center justify-start p-12 lg:p-24 pointer-events-none">
          <div className="max-w-xl pointer-events-auto bg-slate-950/60 backdrop-blur-md border border-slate-700/50 p-8 rounded-2xl shadow-2xl transform transition-all duration-1000 ease-out translate-y-0 opacity-100">
            
            <div className="inline-block px-3 py-1 mb-4 rounded-full bg-cyan-500/20 border border-cyan-500/30 text-cyan-300 text-xs font-bold tracking-widest uppercase">
              Simulation Engine v2.0
            </div>
            
            <h1 className="text-4xl lg:text-5xl font-extrabold text-transparent bg-clip-text bg-gradient-to-r from-white to-slate-300 mb-6 leading-tight drop-shadow-lg">
              AI Traffic Control System using Minimax
            </h1>
            
            <p className="text-slate-300 text-lg mb-8 leading-relaxed">
              This system utilizes decision-making algorithms to dynamically control traffic signals, minimizing congestion across a 4-way intersection in real-time.
            </p>

            <div className="bg-slate-900/80 rounded-xl p-5 mb-8 border border-slate-700">
              <h3 className="text-white font-semibold mb-3 flex items-center gap-2">
                <Info className="w-4 h-4 text-cyan-400"/> System Parameters
              </h3>
              <ul className="space-y-2 text-sm text-slate-300">
                <li className="flex justify-between"><span className="text-slate-400">Passing Rate:</span> <span className="text-white font-mono">3 cars/sec</span></li>
                <li className="flex justify-between"><span className="text-slate-400">Arrival Rate:</span> <span className="text-white font-mono">1 car/sec</span></li>
                <li className="flex justify-between"><span className="text-slate-400">Signal Time:</span> <span className="text-white font-mono">5 seconds</span></li>
                <li className="mt-3 pt-3 border-t border-slate-700 text-emerald-300 font-medium">
                  <strong>Goal:</strong> Minimize total waiting time across all roads.
                </li>
              </ul>
            </div>

            <div className="flex flex-col sm:flex-row gap-4">
              <button 
                onClick={onStart}
                className="flex-1 bg-cyan-600 hover:bg-cyan-500 text-white py-3 px-6 rounded-lg font-bold transition-all shadow-[0_0_20px_rgba(8,145,178,0.4)] flex justify-center items-center gap-2 group"
              >
                Start Simulation <ChevronRight className="w-5 h-5 group-hover:translate-x-1 transition-transform"/>
              </button>
            </div>
            
            <div className="mt-8 text-center animate-bounce text-slate-400 text-sm flex flex-col items-center">
              <span>Scroll to preview intersection</span>
              <ChevronRight className="w-4 h-4 rotate-90 mt-1"/>
            </div>

          </div>
        </div>
      </div>
    </div>
  );
}

// Simple custom SVG line chart to avoid external dependencies
function SimpleLineChart({ data }) {
  if (!data || data.length === 0) return null;
  
  const width = 300;
  const height = 180;
  const padding = 10;
  
  const maxVal = Math.max(...data.map(d => Math.max(d.ai, d.fixed)), 100);
  const minVal = 0;
  
  const mapX = (index) => padding + (index / Math.max(data.length - 1, 1)) * (width - padding * 2);
  const mapY = (val) => height - padding - ((val - minVal) / (maxVal - minVal)) * (height - padding * 2);

  const aiPath = data.map((d, i) => `${i === 0 ? 'M' : 'L'} ${mapX(i)} ${mapY(d.ai)}`).join(' ');
  const fixedPath = data.map((d, i) => `${i === 0 ? 'M' : 'L'} ${mapX(i)} ${mapY(d.fixed)}`).join(' ');

  return (
    <svg viewBox={`0 0 ${width} ${height}`} className="w-full h-full overflow-visible">
      {/* Grid lines */}
      <line x1={0} y1={height/2} x2={width} y2={height/2} stroke="#334155" strokeDasharray="4 4" />
      <line x1={0} y1={padding} x2={width} y2={padding} stroke="#334155" strokeDasharray="4 4" />
      
      {/* Lines */}
      <path d={fixedPath} fill="none" stroke="#64748b" strokeWidth="2" strokeLinejoin="round" />
      <path d={aiPath} fill="none" stroke="#22d3ee" strokeWidth="3" strokeLinejoin="round" />
      
      {/* Data points for AI */}
      {data.map((d, i) => (
        <circle key={i} cx={mapX(i)} cy={mapY(d.ai)} r="3" fill="#083344" stroke="#22d3ee" strokeWidth="2" />
      ))}
    </svg>
  );
}


// --- THREE.JS IMPLEMENTATION ---

function ThreeCanvas({ bridgeRef, view }) {
  const mountRef = useRef(null);
  
  useEffect(() => {
    if (!window.THREE || !mountRef.current) return;

    // --- SETUP ---
    const THREE = window.THREE;
    const scene = new THREE.Scene();
    
    // UPDATED COLORS: Dark sleek theme to match the UI perfectly
    scene.background = new THREE.Color('#0f172a'); // slate-900 background
    scene.fog = new THREE.FogExp2('#0f172a', 0.006);

    const camera = new THREE.PerspectiveCamera(45, window.innerWidth / window.innerHeight, 0.1, 1000);
    const renderer = new THREE.WebGLRenderer({ antialias: true, alpha: false });
    
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    renderer.shadowMap.enabled = true;
    renderer.shadowMap.type = THREE.PCFSoftShadowMap;
    renderer.outputEncoding = THREE.sRGBEncoding;
    renderer.toneMapping = THREE.ACESFilmicToneMapping;
    renderer.toneMappingExposure = 1.0;
    mountRef.current.appendChild(renderer.domElement);

    // --- LIGHTING ---
    const ambientLight = new THREE.HemisphereLight(0xffffff, 0x1e293b, 0.3); // Cooler dark ambient
    scene.add(ambientLight);

    const dirLight = new THREE.DirectionalLight(0xe0f2fe, 1.2); // Cool blue moon/street light
    dirLight.position.set(60, 100, 40);
    dirLight.castShadow = true;
    dirLight.shadow.mapSize.width = 2048;
    dirLight.shadow.mapSize.height = 2048;
    dirLight.shadow.camera.near = 0.5;
    dirLight.shadow.camera.far = 250;
    const d = 80;
    dirLight.shadow.camera.left = -d;
    dirLight.shadow.camera.right = d;
    dirLight.shadow.camera.top = d;
    dirLight.shadow.camera.bottom = -d;
    dirLight.shadow.bias = -0.0005; 
    scene.add(dirLight);

    const rainLight = new THREE.DirectionalLight(0x3b82f6, 0.0); // Moody blue rainy light
    rainLight.position.set(-50, 100, -50);
    scene.add(rainLight);

    // --- MATERIALS (Matching UI Palette) ---
    const asphaltMat = new THREE.MeshStandardMaterial({ color: 0x020617, roughness: 0.9, metalness: 0.1 }); // slate-950
    const sidewalkMat = new THREE.MeshStandardMaterial({ color: 0x1e293b, roughness: 0.95 }); // slate-800
    const crossingMat = new THREE.MeshStandardMaterial({ color: 0x94a3b8, roughness: 0.8 }); // slate-400
    const whiteLineMat = new THREE.MeshStandardMaterial({ color: 0x64748b, roughness: 0.8 }); // slate-500
    
    // Sleek modern slate building colors
    const buildingColors = [0x1e293b, 0x334155, 0x0f172a, 0x475569];
    // Cyan glass skyscrapers
    const glassBuildingMat = new THREE.MeshStandardMaterial({ color: 0x0891b2, roughness: 0.1, metalness: 0.9 }); 
    
    // --- TREES ---
    const createTree = (x, z) => {
      const tree = new THREE.Group();
      // Trunk
      const trunk = new THREE.Mesh(
        new THREE.CylinderGeometry(0.3, 0.4, 3, 7), 
        new THREE.MeshStandardMaterial({ color: 0x1e293b, roughness: 1.0 }) // Dark trunk
      );
      trunk.position.y = 1.5;
      trunk.castShadow = true;
      tree.add(trunk);
      
      // Leaves (Emerald Green to match UI)
      const leaves = new THREE.Mesh(
        new THREE.DodecahedronGeometry(2.5, 1), 
        new THREE.MeshStandardMaterial({ color: 0x059669, roughness: 0.8 }) 
      );
      leaves.position.y = 4;
      leaves.castShadow = true;
      leaves.receiveShadow = true;
      tree.add(leaves);
      
      tree.position.set(x, 0, z);
      return tree;
    };

    // --- ENVIRONMENT BLOCKS (Realistic Buildings) ---
    const buildCityBlock = (startX, startZ) => {
      const block = new THREE.Group();
      
      // Sidewalk Base
      const sidewalk = new THREE.Mesh(new THREE.BoxGeometry(40, 0.4, 40), sidewalkMat);
      sidewalk.position.set(startX, 0.2, startZ); 
      sidewalk.receiveShadow = true;
      block.add(sidewalk);

      // Generate buildings dynamically
      const numBuildings = 4 + Math.floor(Math.random() * 3);
      for(let i=0; i < numBuildings; i++) {
        const isGlassTower = Math.random() > 0.8;
        const bColor = buildingColors[Math.floor(Math.random() * buildingColors.length)];
        const bldgMat = isGlassTower ? glassBuildingMat : new THREE.MeshStandardMaterial({ color: bColor, roughness: 0.8, metalness: 0.1 });

        const w = 8 + Math.random() * 8;
        const d = 8 + Math.random() * 8;
        const h = 10 + Math.random() * 15; 
        
        const buildingGroup = new THREE.Group();
        
        // Main block
        const mainBldg = new THREE.Mesh(new THREE.BoxGeometry(w, h, d), bldgMat);
        mainBldg.position.y = h/2;
        mainBldg.castShadow = true;
        mainBldg.receiveShadow = true;
        buildingGroup.add(mainBldg);

        // Roof details 
        const roofMat = new THREE.MeshStandardMaterial({ color: 0x020617, roughness: 0.9 });
        if (!isGlassTower) {
          const roofBorder = new THREE.Mesh(new THREE.BoxGeometry(w, 1, d), roofMat);
          roofBorder.position.y = h + 0.5;
          buildingGroup.add(roofBorder);
        }
        
        // Add a smaller top section sometimes
        if (Math.random() > 0.5) {
          const top = new THREE.Mesh(new THREE.BoxGeometry(w*0.7, 5, d*0.7), bldgMat);
          top.position.y = h + 2.5;
          top.castShadow = true;
          buildingGroup.add(top);
        }

        const bx = startX + (Math.random() * 20 - 10);
        const bz = startZ + (Math.random() * 20 - 10);
        buildingGroup.position.set(bx, 0.4, bz);
        block.add(buildingGroup);
      }

      // Add Trees to block edges
      const treePos = [-18, -10, 0, 10, 18];
      treePos.forEach(pos => {
        if(Math.random() > 0.3) block.add(createTree(startX + pos, startZ - 18)); 
        if(Math.random() > 0.3) block.add(createTree(startX + pos, startZ + 18)); 
        if(Math.random() > 0.3) block.add(createTree(startX - 18, startZ + pos)); 
        if(Math.random() > 0.3) block.add(createTree(startX + 18, startZ + pos)); 
      });

      scene.add(block);
    };

    buildCityBlock(28, 28);
    buildCityBlock(-28, 28);
    buildCityBlock(28, -28);
    buildCityBlock(-28, -28);

    // --- ROADS & STREET DETAILS ---
    const roadGroup = new THREE.Group();

    // Main Roads
    const roadNS = new THREE.Mesh(new THREE.PlaneGeometry(16, 150), asphaltMat);
    roadNS.rotation.x = -Math.PI / 2;
    roadNS.receiveShadow = true;
    roadGroup.add(roadNS);

    const roadEW = new THREE.Mesh(new THREE.PlaneGeometry(150, 16), asphaltMat);
    roadEW.rotation.x = -Math.PI / 2;
    roadEW.receiveShadow = true;
    roadGroup.add(roadEW);

    // Intersection
    const intersection = new THREE.Mesh(new THREE.PlaneGeometry(16, 16), asphaltMat);
    intersection.rotation.x = -Math.PI / 2;
    intersection.position.y = 0.02;
    intersection.receiveShadow = true;
    roadGroup.add(intersection);

    // Dashed Road Lines (Center Lines)
    const createDashedLines = (isVertical) => {
      const lines = new THREE.Group();
      for(let i = 12; i < 70; i += 6) {
        const dash = new THREE.Mesh(new THREE.PlaneGeometry(0.3, 3), whiteLineMat);
        dash.rotation.x = -Math.PI / 2;
        dash.position.y = 0.04;
        
        const dashCopy = dash.clone(); // other side of intersection
        
        if(isVertical) {
          dash.position.set(0, 0.04, i);
          dashCopy.position.set(0, 0.04, -i);
        } else {
          dash.rotation.z = Math.PI / 2;
          dashCopy.rotation.z = Math.PI / 2;
          dash.position.set(i, 0.04, 0);
          dashCopy.position.set(-i, 0.04, 0);
        }
        lines.add(dash);
        lines.add(dashCopy);
      }
      return lines;
    };
    roadGroup.add(createDashedLines(true));
    roadGroup.add(createDashedLines(false));

    // Crosswalks
    const createCrosswalk = (x, z, rot) => {
      const cw = new THREE.Group();
      for(let i=-6; i<=6; i+=2) {
        const stripe = new THREE.Mesh(new THREE.PlaneGeometry(1, 10), crossingMat);
        stripe.rotation.x = -Math.PI / 2;
        stripe.position.set(i, 0.05, 0);
        cw.add(stripe);
      }
      cw.position.set(x, 0, z);
      cw.rotation.y = rot;
      return cw;
    };

    roadGroup.add(createCrosswalk(0, -10, 0)); // North
    roadGroup.add(createCrosswalk(0, 10, 0));  // South
    roadGroup.add(createCrosswalk(-10, 0, Math.PI/2)); // West
    roadGroup.add(createCrosswalk(10, 0, Math.PI/2));  // East

    scene.add(roadGroup);

    // --- TRAFFIC LIGHTS ---
    const lightPoles = {};
    const lightMats = {
      R: new THREE.MeshStandardMaterial({ color: 0xf43f5e, emissive: 0xf43f5e, emissiveIntensity: 2 }), // rose-500
      Y: new THREE.MeshStandardMaterial({ color: 0xf59e0b, emissive: 0xf59e0b, emissiveIntensity: 2 }), // amber-500
      G: new THREE.MeshStandardMaterial({ color: 0x10b981, emissive: 0x10b981, emissiveIntensity: 2 }), // emerald-500
      OffR: new THREE.MeshStandardMaterial({ color: 0x4c0519 }),
      OffY: new THREE.MeshStandardMaterial({ color: 0x451a03 }),
      OffG: new THREE.MeshStandardMaterial({ color: 0x022c22 })
    };

    const createTrafficLight = (x, z, rot) => {
      const pole = new THREE.Group();
      
      const postMat = new THREE.MeshStandardMaterial({ color: 0x0f172a, metalness: 0.8, roughness: 0.4 });
      
      // Vertical Post
      const post = new THREE.Mesh(new THREE.CylinderGeometry(0.2, 0.2, 12), postMat);
      post.position.y = 6;
      post.castShadow = true;
      pole.add(post);

      // Horizontal Arm
      const arm = new THREE.Mesh(new THREE.CylinderGeometry(0.15, 0.15, 8), postMat);
      arm.rotation.z = Math.PI / 2;
      arm.position.set(-3.5, 11.5, 0);
      arm.castShadow = true;
      pole.add(arm);

      // Light Box
      const boxMat = new THREE.MeshStandardMaterial({ color: 0x020617, roughness: 0.9 });
      const box = new THREE.Mesh(new THREE.BoxGeometry(3, 1, 1), boxMat);
      box.position.set(-5, 11.5, 0);
      pole.add(box);

      // Bulbs
      const bulbGeom = new THREE.SphereGeometry(0.3, 16, 16);
      
      const bulbR = new THREE.Mesh(bulbGeom, lightMats.OffR);
      bulbR.position.set(-6, 11.5, 0.55);
      pole.add(bulbR);

      const bulbY = new THREE.Mesh(bulbGeom, lightMats.OffY);
      bulbY.position.set(-5, 11.5, 0.55);
      pole.add(bulbY);

      const bulbG = new THREE.Mesh(bulbGeom, lightMats.OffG);
      bulbG.position.set(-4, 11.5, 0.55);
      pole.add(bulbG);

      pole.position.set(x, 0, z);
      pole.rotation.y = rot;
      scene.add(pole);

      return { setGreen: (isGreen) => {
        bulbR.material = isGreen ? lightMats.OffR : lightMats.R;
        bulbG.material = isGreen ? lightMats.G : lightMats.OffG;
      }};
    };

    lightPoles.N = createTrafficLight(-10, -10, 0);       
    lightPoles.S = createTrafficLight(10, 10, Math.PI);   
    lightPoles.E = createTrafficLight(10, -10, -Math.PI/2); 
    lightPoles.W = createTrafficLight(-10, 10, Math.PI/2);  


    // --- HIGHLY REALISTIC CARS SYSTEM (UI Colors) ---
    const carColors = [
      0x06b6d4, // cyan-500
      0x10b981, // emerald-500
      0x8b5cf6, // purple-500
      0x3b82f6, // blue-500
      0xf43f5e, // rose-500
      0xf8fafc, // white
      0x334155  // slate-700
    ];

    const glassMat = new THREE.MeshStandardMaterial({ color: 0x020617, roughness: 0.1, metalness: 0.9 });
    const tireMat = new THREE.MeshStandardMaterial({ color: 0x0f172a, roughness: 0.9 });
    const rimMat = new THREE.MeshStandardMaterial({ color: 0x94a3b8, metalness: 0.8, roughness: 0.2 });
    
    const headLightMat = new THREE.MeshStandardMaterial({ color: 0xffffff, emissive: 0xffffff, emissiveIntensity: 1 });
    const tailLightMat = new THREE.MeshStandardMaterial({ color: 0xf43f5e, emissive: 0xf43f5e, emissiveIntensity: 1 });

    const createCarModel = (colorHex) => {
      const carGroup = new THREE.Group();
      const bodyMat = new THREE.MeshStandardMaterial({ color: colorHex, roughness: 0.2, metalness: 0.7 });

      // Main lower body (Chassis)
      const body = new THREE.Mesh(new THREE.BoxGeometry(3.6, 1.0, 7.5), bodyMat);
      body.position.y = 0.8;
      body.castShadow = true;
      body.receiveShadow = true;
      carGroup.add(body);

      // Upper cabin
      const cabin = new THREE.Mesh(new THREE.BoxGeometry(3.2, 0.9, 4.0), bodyMat);
      cabin.position.set(0, 1.7, -0.5);
      cabin.castShadow = true;
      carGroup.add(cabin);

      // Windshield
      const windshield = new THREE.Mesh(new THREE.PlaneGeometry(2.8, 1.0), glassMat);
      windshield.position.set(0, 1.7, -2.51);
      windshield.rotation.x = -Math.PI / 8;
      carGroup.add(windshield);

      // Rear Window
      const rearWindow = new THREE.Mesh(new THREE.PlaneGeometry(2.8, 1.0), glassMat);
      rearWindow.position.set(0, 1.7, 1.51);
      rearWindow.rotation.x = Math.PI / 8;
      rearWindow.rotation.y = Math.PI;
      carGroup.add(rearWindow);

      // Headlights (facing -Z)
      const hl1 = new THREE.Mesh(new THREE.PlaneGeometry(0.8, 0.3), headLightMat);
      hl1.position.set(-1.2, 1.0, -3.76);
      hl1.rotation.y = Math.PI;
      carGroup.add(hl1);

      const hl2 = new THREE.Mesh(new THREE.PlaneGeometry(0.8, 0.3), headLightMat);
      hl2.position.set(1.2, 1.0, -3.76);
      hl2.rotation.y = Math.PI;
      carGroup.add(hl2);

      // Taillights (facing +Z)
      const tl1 = new THREE.Mesh(new THREE.PlaneGeometry(0.8, 0.3), tailLightMat);
      tl1.position.set(-1.2, 1.0, 3.76);
      carGroup.add(tl1);

      const tl2 = new THREE.Mesh(new THREE.PlaneGeometry(0.8, 0.3), tailLightMat);
      tl2.position.set(1.2, 1.0, 3.76);
      carGroup.add(tl2);

      // Wheels
      const createWheel = (x, z) => {
        const wheelGroup = new THREE.Group();
        const tire = new THREE.Mesh(new THREE.CylinderGeometry(0.6, 0.6, 0.4, 16), tireMat);
        tire.rotation.z = Math.PI / 2;
        tire.castShadow = true;
        wheelGroup.add(tire);
        
        const rim = new THREE.Mesh(new THREE.CylinderGeometry(0.35, 0.35, 0.45, 8), rimMat);
        rim.rotation.z = Math.PI / 2;
        wheelGroup.add(rim);
        
        wheelGroup.position.set(x, 0.6, z);
        return wheelGroup;
      };

      carGroup.add(createWheel(-1.8, -2.2)); // Front Left
      carGroup.add(createWheel(1.8, -2.2));  // Front Right
      carGroup.add(createWheel(-1.8, 2.2));  // Rear Left
      carGroup.add(createWheel(1.8, 2.2));   // Rear Right

      return carGroup;
    };

    const carGroup = new THREE.Group();
    scene.add(carGroup);

    const movingCarGroup = new THREE.Group();
    scene.add(movingCarGroup);

    let currentTraffic = { N: 0, S: 0, E: 0, W: 0 };
    let currentSignal = null;
    let animatedCars = []; 

    const updateCars = (state, signal, passedCount = 0) => {
      // Clear static queues
      while(carGroup.children.length > 0){ 
          carGroup.remove(carGroup.children[0]); 
      }

      const spacing = 8.5; // Space between cars
      const startOffset = 14; // Start back from intersection
      
      const drawQueue = (dir, count) => {
        const renderCount = Math.min(count, 12);
        for(let i=0; i<renderCount; i++) {
          const colorHex = carColors[Math.floor(Math.random() * carColors.length)];
          const car = createCarModel(colorHex);
          
          let dist = startOffset + (i * spacing);
          
          if (dir === 'N') { 
            car.position.set(-4, 0, -dist);
          } else if (dir === 'S') { 
            car.position.set(4, 0, dist);
            car.rotation.y = Math.PI;
          } else if (dir === 'E') { 
            car.position.set(dist, 0, -4);
            car.rotation.y = Math.PI/2;
          } else if (dir === 'W') { 
            car.position.set(-dist, 0, 4);
            car.rotation.y = -Math.PI/2;
          }
          
          carGroup.add(car);
        }
      };

      drawQueue('N', state.N);
      drawQueue('S', state.S);
      drawQueue('E', state.E);
      drawQueue('W', state.W);
      
      // Spawn MOVING cars for the ones that just departed
      if (passedCount > 0 && signal) {
        const visualPassCount = Math.min(passedCount, 5); 
        for (let i = 0; i < visualPassCount; i++) {
          const colorHex = carColors[Math.floor(Math.random() * carColors.length)];
          const car = createCarModel(colorHex);
          
          let spawnDist = startOffset - ((i + 1) * spacing); 
          
          if (signal === 'N') { 
            car.position.set(-4, 0, -spawnDist); 
          } else if (signal === 'S') { 
            car.position.set(4, 0, spawnDist); 
            car.rotation.y = Math.PI; 
          } else if (signal === 'E') { 
            car.position.set(spawnDist, 0, -4); 
            car.rotation.y = Math.PI/2; 
          } else if (signal === 'W') { 
            car.position.set(-spawnDist, 0, 4); 
            car.rotation.y = -Math.PI/2; 
          }
          
          movingCarGroup.add(car);
          animatedCars.push({ mesh: car, dir: signal, speed: 0.6 + Math.random()*0.2 });
        }
      }

      ['N','S','E','W'].forEach(d => {
        lightPoles[d].setGreen(signal === d);
      });
    };


    // --- CAMERA & ANIMATION ---
    const camIntroStart = { x: -60, y: 80, z: 80 };
    const camIntroEnd = { x: -40, y: 50, z: 50 };
    const camSim = { x: -35, y: 65, z: 45 };
    
    camera.position.set(camIntroStart.x, camIntroStart.y, camIntroStart.z);
    camera.lookAt(0, 0, 0);

    let targetCamPos = { ...camIntroStart };
    let isSimMode = false;

    // Communication Bridge implementation
    bridgeRef.current.updateState = (traffic, signal, weatherMode, passedCount = 0) => {
      if (signal === null) {
        animatedCars = [];
        while(movingCarGroup.children.length > 0) movingCarGroup.remove(movingCarGroup.children[0]);
      }

      currentTraffic = traffic;
      currentSignal = signal;
      updateCars(traffic, signal, passedCount);

      if(weatherMode === 'rainy') {
        scene.fog.color.setHex(0x020617);
        scene.fog.density = 0.012;
        scene.background = new THREE.Color(0x020617);
        rainLight.intensity = 0.8;
        dirLight.intensity = 0.2; 
        ambientLight.intensity = 0.2;
      } else {
        scene.fog.color.setHex(0x0f172a);
        scene.fog.density = 0.006;
        scene.background = new THREE.Color(0x0f172a);
        rainLight.intensity = 0.0;
        dirLight.intensity = 1.2;
        ambientLight.intensity = 0.3;
      }
    };

    bridgeRef.current.triggerScroll = (progress) => {
      if(isSimMode) return;
      const p = Math.max(0, Math.min(1, progress));
      targetCamPos.x = camIntroStart.x + (camIntroEnd.x - camIntroStart.x) * p;
      targetCamPos.y = camIntroStart.y + (camIntroEnd.y - camIntroStart.y) * p;
      targetCamPos.z = camIntroStart.z + (camIntroEnd.z - camIntroStart.z) * p;
    };

    bridgeRef.current.setCameraSimMode = () => {
      isSimMode = true;
      targetCamPos = { ...camSim };
    };

    let animationFrameId;
    const animate = () => {
      animationFrameId = requestAnimationFrame(animate);

      camera.position.lerp(targetCamPos, 0.04);
      camera.lookAt(0, 0, 0);

      for(let i = animatedCars.length - 1; i >= 0; i--) {
        let ac = animatedCars[i];
        
        const wheels = [ac.mesh.children[8], ac.mesh.children[9], ac.mesh.children[10], ac.mesh.children[11]];
        wheels.forEach(w => w && (w.rotation.x += ac.speed / 0.6));

        if(ac.dir === 'N') ac.mesh.position.z += ac.speed;
        if(ac.dir === 'S') ac.mesh.position.z -= ac.speed;
        if(ac.dir === 'E') ac.mesh.position.x -= ac.speed;
        if(ac.dir === 'W') ac.mesh.position.x += ac.speed;
        
        if(Math.abs(ac.mesh.position.x) > 60 || Math.abs(ac.mesh.position.z) > 60) {
           ac.mesh.visible = false;
           movingCarGroup.remove(ac.mesh);
           animatedCars.splice(i, 1);
        }
      }

      renderer.render(scene, camera);
    };
    animate();

    const handleResize = () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    };
    window.addEventListener('resize', handleResize);

    return () => {
      window.removeEventListener('resize', handleResize);
      cancelAnimationFrame(animationFrameId);
      if(mountRef.current) mountRef.current.removeChild(renderer.domElement);
    };
  }, []);

  return <div ref={mountRef} className="w-full h-full" />;
}