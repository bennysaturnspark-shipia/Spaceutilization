import React, { useState, useMemo } from 'react';

// Pre-populated initial mock data to showcase the layout immediately for each floor
const generateInitialBins = (floorNum) => {
  const binsList = [];
  const rows = ['A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J'];
  
  // Sample products to randomly disperse based on the floor characteristics
  const sampleProducts = [
    { name: 'Ergonomic Chair Pro', sku: 'FUR-CH-09', volume: 15 },
    { name: 'Ultra-Wide Monitor 34"', sku: 'TEC-MO-34', volume: 10 },
    { name: 'Smart LED Desk Lamp', sku: 'TEC-LA-02', volume: 4 },
    { name: 'Premium Mechanical Keyboard', sku: 'TEC-KB-88', volume: 2 },
    { name: 'Heavy Duty Storage Rack Set', sku: 'IND-RA-11', volume: 30 },
    { name: 'Eco-friendly Cardboard Boxes', sku: 'PKG-BX-04', volume: 1 }
  ];

  rows.forEach((row, rowIndex) => {
    for (let col = 1; col <= 10; col++) {
      const id = `${row}-${col.toString().padStart(2, '0')}`;
      const maxVolume = 100; // default maximum volume/capacity unit
      let items = [];
      
      // Inject some mock occupancy logic unique to each floor level
      const seed = (rowIndex * 10 + col) + (floorNum * 7);
      
      // Floor 1 has higher density (more bulky items); higher floors have less utilization
      const floorMultiplier = Math.max(0.2, (6 - floorNum) / 5); 
      const probabilityMod = seed % 10;

      if (probabilityMod < 3 * floorMultiplier) {
        // Low utilization (0 - 30%) -> Green
        const p = sampleProducts[seed % sampleProducts.length];
        const qty = Math.floor(Math.random() * 2) + 1;
        items.push({
          id: `${id}-item-1`,
          productName: p.name,
          sku: p.sku,
          quantity: qty,
          unitVolume: p.volume,
          totalVolume: p.volume * qty
        });
      } else if (probabilityMod >= 3 && probabilityMod < 5 * floorMultiplier) {
        // Medium utilization (30 - 50%) -> Yellow
        const p = sampleProducts[(seed + 1) % sampleProducts.length];
        const qty = Math.floor(Math.random() * 2) + 2;
        items.push({
          id: `${id}-item-1`,
          productName: p.name,
          sku: p.sku,
          quantity: qty,
          unitVolume: p.volume,
          totalVolume: p.volume * qty
        });
      } else if (probabilityMod >= 5 && probabilityMod < 7 * floorMultiplier) {
        // High utilization (50 - 70%) -> Orange
        const p1 = sampleProducts[(seed + 2) % sampleProducts.length];
        const p2 = sampleProducts[(seed + 3) % sampleProducts.length];
        items.push(
          { id: `${id}-item-1`, productName: p1.name, sku: p1.sku, quantity: 2, unitVolume: p1.volume, totalVolume: p1.volume * 2 },
          { id: `${id}-item-2`, productName: p2.name, sku: p2.sku, quantity: 1, unitVolume: p2.volume, totalVolume: p2.volume * 1 }
        );
      } else if (probabilityMod >= 7 && probabilityMod < 8.5 * floorMultiplier) {
        // Very high utilization (70 - 90%) -> Red
        const p = sampleProducts[4]; // Heavy rack
        items.push({
          id: `${id}-item-1`,
          productName: p.name,
          sku: p.sku,
          quantity: 2,
          unitVolume: p.volume,
          totalVolume: p.volume * 2
        });
      } else if (probabilityMod >= 8.5 && probabilityMod < 9.5 * floorMultiplier) {
        // Full utilization (100%) -> Purple
        items.push({
          id: `${id}-item-1`,
          productName: 'Heavy Duty Storage Rack Set',
          sku: 'IND-RA-11',
          quantity: 3,
          unitVolume: 30,
          totalVolume: 90
        });
        items.push({
          id: `${id}-item-2`,
          productName: 'Accessory pack',
          sku: 'ACC-PK-01',
          quantity: 5,
          unitVolume: 2,
          totalVolume: 10
        });
      }

      const currentVolume = items.reduce((acc, curr) => acc + curr.totalVolume, 0);

      binsList.push({
        id,
        row,
        col,
        maxVolume,
        currentVolume,
        items
      });
    }
  });
  return binsList;
};

export default function App() {
  // We manage 5 distinct, independent floors
  const floors = [5, 4, 3, 2, 1];
  const [activeFloor, setActiveFloor] = useState(1);

  // Initialize independent states for all floors
  const [binsByFloor, setBinsByFloor] = useState(() => ({
    1: generateInitialBins(1),
    2: generateInitialBins(2),
    3: generateInitialBins(3),
    4: generateInitialBins(4),
    5: generateInitialBins(5),
  }));

  const [selectedBinId, setSelectedBinId] = useState('A-01');
  const [filterSearch, setFilterSearch] = useState('');
  const [filterUtil, setFilterUtil] = useState('all'); // all, low, medium, high, critical, full, empty

  // Putaway Form State
  const [productName, setProductName] = useState('');
  const [sku, setSku] = useState('');
  const [quantity, setQuantity] = useState(1);
  const [unitVolume, setUnitVolume] = useState(5);
  const [putawayBinId, setPutawayBinId] = useState('A-01');

  // Interactive Alerts & Notifications
  const [alertMessage, setAlertMessage] = useState(null);

  const showAlert = (message, type = 'success') => {
    setAlertMessage({ message, type });
    setTimeout(() => {
      setAlertMessage(null);
    }, 4000);
  };

  // Extract bins for the currently active floor
  const bins = useMemo(() => {
    return binsByFloor[activeFloor] || [];
  }, [binsByFloor, activeFloor]);

  // Find Currently Inspected Bin on the active floor
  const selectedBin = useMemo(() => {
    return bins.find(b => b.id === selectedBinId) || bins[0] || { id: 'A-01', currentVolume: 0, maxVolume: 100, items: [] };
  }, [bins, selectedBinId]);

  // Helper to resolve utilization group & Tailwind classes
  const getUtilThreshold = (pct) => {
    if (pct === 0) return { label: 'Empty', color: 'bg-slate-100 hover:bg-slate-200 border-slate-300 text-slate-700', badge: 'bg-slate-100 text-slate-800' };
    if (pct > 0 && pct <= 30) return { label: '0-30% (Low)', color: 'bg-emerald-500 hover:bg-emerald-600 text-white border-emerald-600', badge: 'bg-emerald-100 text-emerald-800 border-emerald-200' };
    if (pct > 30 && pct <= 50) return { label: '30-50% (Medium)', color: 'bg-yellow-400 hover:bg-yellow-500 text-slate-900 border-yellow-500', badge: 'bg-yellow-100 text-yellow-800 border-yellow-200' };
    if (pct > 50 && pct <= 70) return { label: '50-70% (High)', color: 'bg-orange-500 hover:bg-orange-600 text-white border-orange-600', badge: 'bg-orange-100 text-orange-800 border-orange-200' };
    if (pct > 70 && pct < 100) return { label: '70-90% (Critical)', color: 'bg-red-500 hover:bg-red-600 text-white border-red-600', badge: 'bg-red-100 text-red-800 border-red-200' };
    return { label: '100% (Full)', color: 'bg-purple-600 hover:bg-purple-700 text-white border-purple-700 pulse-glow', badge: 'bg-purple-100 text-purple-800 border-purple-200' };
  };

  // Filter Bins according to search criteria
  const filteredBins = useMemo(() => {
    return bins.map(bin => {
      const pct = (bin.currentVolume / bin.maxVolume) * 100;
      
      // Match utility criteria
      let matchUtil = true;
      if (filterUtil === 'low') matchUtil = pct > 0 && pct <= 30;
      else if (filterUtil === 'medium') matchUtil = pct > 30 && pct <= 50;
      else if (filterUtil === 'high') matchUtil = pct > 50 && pct <= 70;
      else if (filterUtil === 'critical') matchUtil = pct > 70 && pct < 100;
      else if (filterUtil === 'full') matchUtil = pct >= 100;
      else if (filterUtil === 'empty') matchUtil = pct === 0;

      // Match search criteria
      let matchSearch = true;
      if (filterSearch.trim() !== '') {
        const query = filterSearch.toLowerCase();
        const matchesBinId = bin.id.toLowerCase().includes(query);
        const matchesProduct = bin.items.some(
          item => item.productName.toLowerCase().includes(query) || item.sku.toLowerCase().includes(query)
        );
        matchSearch = matchesBinId || matchesProduct;
      }

      return {
        ...bin,
        utilizationPct: pct,
        isMatched: matchUtil && matchSearch
      };
    });
  }, [bins, filterSearch, filterUtil]);

  // Calculate real-time stats for the active floor
  const activeFloorStats = useMemo(() => {
    let totalMax = 0;
    let totalUsed = 0;
    let categoryCounts = { empty: 0, low: 0, medium: 0, high: 0, critical: 0, full: 0 };
    let totalItemsCount = 0;

    bins.forEach(b => {
      totalMax += b.maxVolume;
      totalUsed += b.currentVolume;
      totalItemsCount += b.items.reduce((acc, cur) => acc + cur.quantity, 0);

      const pct = (b.currentVolume / b.maxVolume) * 100;
      if (pct === 0) categoryCounts.empty++;
      else if (pct <= 30) categoryCounts.low++;
      else if (pct <= 50) categoryCounts.medium++;
      else if (pct <= 70) categoryCounts.high++;
      else if (pct < 100) categoryCounts.critical++;
      else categoryCounts.full++;
    });

    const globalPct = totalMax > 0 ? (totalUsed / totalMax) * 100 : 0;

    return {
      globalPct: globalPct.toFixed(1),
      totalMax,
      totalUsed,
      totalItemsCount,
      categoryCounts
    };
  }, [bins]);

  // Calculate quick average utilization metrics for ALL floors to display on selector buttons
  const floorsUtilizationRates = useMemo(() => {
    const rates = {};
    Object.keys(binsByFloor).forEach(fKey => {
      const fBins = binsByFloor[fKey];
      const totalMax = fBins.reduce((acc, b) => acc + b.maxVolume, 0);
      const totalUsed = fBins.reduce((acc, b) => acc + b.currentVolume, 0);
      rates[fKey] = totalMax > 0 ? Math.round((totalUsed / totalMax) * 100) : 0;
    });
    return rates;
  }, [binsByFloor]);

  // Handle putaway product logic
  const handlePutawaySubmit = (e) => {
    e.preventDefault();

    if (!productName || !sku) {
      showAlert('Please enter both Product Name and SKU.', 'error');
      return;
    }

    const targetBin = bins.find(b => b.id === putawayBinId);
    if (!targetBin) {
      showAlert(`Bin ${putawayBinId} does not exist on Floor ${activeFloor}.`, 'error');
      return;
    }

    const itemTotalVolume = quantity * parseFloat(unitVolume);
    const prospectiveVolume = targetBin.currentVolume + itemTotalVolume;

    if (prospectiveVolume > targetBin.maxVolume) {
      showAlert(`Over-capacity Alert! Adding this product exceeds Bin ${putawayBinId}'s maximum capacity of ${targetBin.maxVolume} units. (Required: ${prospectiveVolume} units).`, 'error');
      return;
    }

    // Append product to bin specifically for active floor
    const updatedBins = bins.map(b => {
      if (b.id === putawayBinId) {
        const newItem = {
          id: `${putawayBinId}-item-${Date.now()}`,
          productName,
          sku: sku.toUpperCase().trim(),
          quantity: parseInt(quantity, 10),
          unitVolume: parseFloat(unitVolume),
          totalVolume: itemTotalVolume
        };
        return {
          ...b,
          currentVolume: b.currentVolume + itemTotalVolume,
          items: [...b.items, newItem]
        };
      }
      return b;
    });

    setBinsByFloor(prev => ({
      ...prev,
      [activeFloor]: updatedBins
    }));

    showAlert(`Successfully put away ${quantity}x "${productName}" into Level ${activeFloor}, Bin ${putawayBinId}.`);
    setQuantity(1);
  };

  // Remove individual item from a specific bin
  const handleRemoveItem = (binId, itemId) => {
    const updatedBins = bins.map(b => {
      if (b.id === binId) {
        const filteredItems = b.items.filter(item => item.id !== itemId);
        const newVolume = filteredItems.reduce((acc, curr) => acc + curr.totalVolume, 0);
        return {
          ...b,
          currentVolume: newVolume,
          items: filteredItems
        };
      }
      return b;
    });

    setBinsByFloor(prev => ({
      ...prev,
      [activeFloor]: updatedBins
    }));

    showAlert(`Removed item from Bin ${binId} on Level ${activeFloor}.`);
  };

  // Clear all items in selected bin
  const handleClearBin = (binId) => {
    const updatedBins = bins.map(b => {
      if (b.id === binId) {
        return {
          ...b,
          currentVolume: 0,
          items: []
        };
      }
      return b;
    });

    setBinsByFloor(prev => ({
      ...prev,
      [activeFloor]: updatedBins
    }));

    showAlert(`Fully cleared Bin ${binId} on Level ${activeFloor}.`);
  };

  // Change Max Capacity of a Bin
  const handleUpdateCapacity = (binId, newCap) => {
    const parsedCap = parseFloat(newCap);
    if (isNaN(parsedCap) || parsedCap <= 0) {
      showAlert("Invalid capacity limit entered.", "error");
      return;
    }
    const updatedBins = bins.map(b => {
      if (b.id === binId) {
        return {
          ...b,
          maxVolume: parsedCap
        };
      }
      return b;
    });

    setBinsByFloor(prev => ({
      ...prev,
      [activeFloor]: updatedBins
    }));

    showAlert(`Updated Bin ${binId} max capacity to ${parsedCap} units.`);
  };

  // Helper trigger to auto-focus putaway drawer to selected Bin
  const selectAndFocusBin = (id) => {
    setSelectedBinId(id);
    setPutawayBinId(id);
  };

  // Reset entire warehouse dataset for all floors
  const handleResetWarehouse = () => {
    setBinsByFloor({
      1: generateInitialBins(1),
      2: generateInitialBins(2),
      3: generateInitialBins(3),
      4: generateInitialBins(4),
      5: generateInitialBins(5),
    });
    showAlert("All floor layouts reset successfully with randomized sample data.");
  };

  return (
    <div className="min-h-screen bg-slate-50 text-slate-800 flex flex-col font-sans">
      
      {/* Styles injected dynamically for custom animations */}
      <style>{`
        @keyframes pulse-border {
          0%, 100% { border-color: rgba(147, 51, 234, 1); box-shadow: 0 0 0 2px rgba(147, 51, 234, 0.4); }
          50% { border-color: rgba(147, 51, 234, 0.6); box-shadow: 0 0 0 6px rgba(147, 51, 234, 0.2); }
        }
        .pulse-glow {
          animation: pulse-border 2s infinite ease-in-out;
        }
      `}</style>

      {/* Header Bar */}
      <header className="bg-white border-b border-slate-200 sticky top-0 z-50 px-6 py-4 shadow-sm">
        <div className="max-w-7xl mx-auto flex flex-col sm:flex-row justify-between items-center gap-4">
          <div className="flex items-center gap-3">
            <div className="bg-slate-900 p-2 rounded-lg flex items-center justify-center shadow-lg border border-slate-800">
              <svg className="h-8 w-8 text-white" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round">
                <path d="M16 18l6-3V3l-6 3-6-3-6 3v12l6 3 6-3z"></path>
                <path d="M12 22V12"></path>
                <path d="M12 12L6 9M12 12l6-3"></path>
              </svg>
            </div>
            <div>
              <div className="flex items-center gap-2">
                <span className="text-xl font-black tracking-wider text-slate-900">Shipia</span>
                <span className="bg-indigo-50 text-indigo-700 text-xs px-2 py-0.5 rounded-full font-semibold border border-indigo-100">Warehouse SaaS</span>
              </div>
              <h1 className="text-xs text-slate-500 font-medium">Multi-Level Space Utilization Mapping Matrix (2D Visualizer)</h1>
            </div>
          </div>

          {/* Quick Stats Summary for current floor */}
          <div className="flex items-center gap-4 text-sm flex-wrap justify-center">
            <div className="bg-slate-50 px-3 py-1.5 rounded-md border border-slate-100">
              <span className="text-xs text-slate-400 block font-semibold uppercase">Level {activeFloor} Util</span>
              <span className="text-base font-bold text-indigo-600">{activeFloorStats.globalPct}%</span>
            </div>
            <div className="bg-slate-50 px-3 py-1.5 rounded-md border border-slate-100">
              <span className="text-xs text-slate-400 block font-semibold uppercase">Items Stored</span>
              <span className="text-base font-bold text-slate-800">{activeFloorStats.totalItemsCount} units</span>
            </div>
            <button 
              onClick={handleResetWarehouse}
              className="bg-white text-slate-700 hover:text-slate-900 hover:bg-slate-100 border border-slate-200 px-4 py-2 rounded-lg text-xs font-semibold transition-all flex items-center gap-1.5 shadow-sm"
            >
              <svg className="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path strokeLinecap="round" strokeLinejoin="round" strokeWidth="2" d="M4 4v5h.582m15.356 2A8.001 8.001 0 1121.21 15H15M9 9H4v5" />
              </svg>
              Regenerate All Levels
            </button>
          </div>
        </div>
      </header>

      {/* Main Content Workspace */}
      <main className="flex-1 max-w-7xl w-full mx-auto p-4 md:p-6 grid grid-cols-1 lg:grid-cols-12 gap-6">
        
        {/* Alerts & Messages Overlay */}
        {alertMessage && (
          <div className="fixed bottom-6 right-6 z-50 animate-bounce">
            <div className={`p-4 rounded-xl shadow-2xl flex items-center gap-3 border ${
              alertMessage.type === 'error' 
                ? 'bg-red-50 text-red-800 border-red-200' 
                : 'bg-emerald-50 text-emerald-800 border-emerald-200'
            }`}>
              {alertMessage.type === 'error' ? (
                <svg className="w-5 h-5 text-red-600" fill="currentColor" viewBox="0 0 20 20"><path fillRule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zM8.707 7.293a1 1 0 00-1.414 1.414L8.586 10l-1.293 1.293a1 1 0 101.414 1.414L10 11.414l1.293 1.293a1 1 0 001.414-1.414L11.414 10l1.293-1.293a1 1 0 00-1.414-1.414L10 8.586 8.707 7.293z" clipRule="evenodd" /></svg>
              ) : (
                <svg className="w-5 h-5 text-emerald-600" fill="currentColor" viewBox="0 0 20 20"><path fillRule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z" clipRule="evenodd" /></svg>
              )}
              <span className="font-semibold text-sm">{alertMessage.message}</span>
            </div>
          </div>
        )}

        {/* LEFT COLUMN: Map View, Filters & Floor Selector (Col span: 8) */}
        <section className="lg:col-span-8 flex flex-col gap-6">
          
          {/* Legend and Utilization Breakdown */}
          <div className="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm">
            <h2 className="text-sm font-bold text-slate-900 mb-4 flex items-center gap-2">
              <span className="w-2.5 h-2.5 bg-indigo-600 rounded-full"></span>
              Color-coded Space Utilization Rules (100-Bin Matrix)
            </h2>
            <div className="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-6 gap-3">
              <div 
                onClick={() => setFilterUtil('empty')}
                className={`p-2.5 rounded-xl border text-center cursor-pointer transition-all ${filterUtil === 'empty' ? 'border-slate-800 bg-slate-50 ring-2 ring-slate-200' : 'border-slate-200 bg-white hover:bg-slate-50'}`}
              >
                <div className="w-full h-2 bg-slate-200 rounded-full mb-1"></div>
                <div className="text-xs font-bold text-slate-800">Empty</div>
                <div className="text-[10px] text-slate-400 font-semibold uppercase">{activeFloorStats.categoryCounts.empty} Bins</div>
              </div>
              <div 
                onClick={() => setFilterUtil('low')}
                className={`p-2.5 rounded-xl border text-center cursor-pointer transition-all ${filterUtil === 'low' ? 'border-emerald-500 bg-emerald-50/40 ring-2 ring-emerald-200' : 'border-slate-200 bg-white hover:bg-slate-50'}`}
              >
                <div className="w-full h-2 bg-emerald-500 rounded-full mb-1"></div>
                <div className="text-xs font-bold text-emerald-800">0 - 30%</div>
                <div className="text-[10px] text-slate-400 font-semibold uppercase">{activeFloorStats.categoryCounts.low} Bins</div>
              </div>
              <div 
                onClick={() => setFilterUtil('medium')}
                className={`p-2.5 rounded-xl border text-center cursor-pointer transition-all ${filterUtil === 'medium' ? 'border-yellow-400 bg-yellow-50/40 ring-2 ring-yellow-200' : 'border-slate-200 bg-white hover:bg-slate-50'}`}
              >
                <div className="w-full h-2 bg-yellow-400 rounded-full mb-1"></div>
                <div className="text-xs font-bold text-yellow-800">30 - 50%</div>
                <div className="text-[10px] text-slate-400 font-semibold uppercase">{activeFloorStats.categoryCounts.medium} Bins</div>
              </div>
              <div 
                onClick={() => setFilterUtil('high')}
                className={`p-2.5 rounded-xl border text-center cursor-pointer transition-all ${filterUtil === 'high' ? 'border-orange-500 bg-orange-50/40 ring-2 ring-orange-200' : 'border-slate-200 bg-white hover:bg-slate-50'}`}
              >
                <div className="w-full h-2 bg-orange-500 rounded-full mb-1"></div>
                <div className="text-xs font-bold text-orange-800">50 - 70%</div>
                <div className="text-[10px] text-slate-400 font-semibold uppercase">{activeFloorStats.categoryCounts.high} Bins</div>
              </div>
              <div 
                onClick={() => setFilterUtil('critical')}
                className={`p-2.5 rounded-xl border text-center cursor-pointer transition-all ${filterUtil === 'critical' ? 'border-red-500 bg-red-50/40 ring-2 ring-red-200' : 'border-slate-200 bg-white hover:bg-slate-50'}`}
              >
                <div className="w-full h-2 bg-red-500 rounded-full mb-1"></div>
                <div className="text-xs font-bold text-red-800">70 - 90%</div>
                <div className="text-[10px] text-slate-400 font-semibold uppercase">{activeFloorStats.categoryCounts.critical} Bins</div>
              </div>
              <div 
                onClick={() => setFilterUtil('full')}
                className={`p-2.5 rounded-xl border text-center cursor-pointer transition-all ${filterUtil === 'full' ? 'border-purple-600 bg-purple-50/40 ring-2 ring-purple-200' : 'border-slate-200 bg-white hover:bg-slate-50'}`}
              >
                <div className="w-full h-2 bg-purple-600 rounded-full mb-1"></div>
                <div className="text-xs font-bold text-purple-800">100% (Full)</div>
                <div className="text-[10px] text-slate-400 font-semibold uppercase">{activeFloorStats.categoryCounts.full} Bins</div>
              </div>
            </div>
            {filterUtil !== 'all' && (
              <div className="mt-3 flex justify-between items-center bg-indigo-50/50 px-3 py-1.5 rounded-lg border border-indigo-100">
                <span className="text-xs text-indigo-700 font-semibold">Active Filter: Showing only {filterUtil.toUpperCase()} bins.</span>
                <button 
                  onClick={() => setFilterUtil('all')}
                  className="text-xs text-indigo-600 hover:text-indigo-800 font-bold underline"
                >
                  Clear filter
                </button>
              </div>
            )}
          </div>

          {/* Interactive Live 2D Visualizer Map with Integrated Elevator Floor Selector */}
          <div className="bg-white p-6 rounded-2xl border border-slate-200 shadow-sm flex-1 flex flex-col min-h-[580px]">
            
            {/* Filter Tools Toolbar */}
            <div className="flex flex-col sm:flex-row gap-3 mb-6 items-center justify-between">
              <div>
                <h3 className="text-lg font-bold text-slate-900 flex items-center gap-2">
                  <span>2D Layout Plan</span>
                  <span className="text-xs bg-indigo-100 text-indigo-800 px-2 py-0.5 rounded-md font-bold">Level {activeFloor}</span>
                </h3>
                <p className="text-xs text-slate-400">Rows A to J, Columns 01 to 10. Bins operate independently per floor level.</p>
              </div>
              
              <div className="flex items-center gap-2 w-full sm:w-auto">
                <div className="relative flex-1 sm:flex-none">
                  <span className="absolute inset-y-0 left-0 flex items-center pl-3 text-slate-400">
                    <svg className="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                      <path strokeLinecap="round" strokeLinejoin="round" strokeWidth="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
                    </svg>
                  </span>
                  <input
                    type="text"
                    placeholder="Search active floor bins/SKUs..."
                    value={filterSearch}
                    onChange={(e) => setFilterSearch(e.target.value)}
                    className="pl-9 pr-4 py-2 w-full sm:w-64 border border-slate-200 rounded-xl text-xs focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500 outline-none transition-all"
                  />
                  {filterSearch && (
                    <button 
                      onClick={() => setFilterSearch('')}
                      className="absolute inset-y-0 right-0 flex items-center pr-3 text-slate-400 hover:text-slate-600"
                    >
                      &times;
                    </button>
                  )}
                </div>
              </div>
            </div>

            {/* Matrix & Floor Selector Layout Container */}
            <div className="flex-1 flex gap-6 border border-slate-150 rounded-2xl bg-slate-50 p-4 overflow-hidden">
              
              {/* VERTICAL FLOOR SELECTOR COLUMN */}
              <div className="flex flex-col justify-between items-center border-r border-slate-200 pr-4">
                <div className="text-[10px] font-black text-slate-400 uppercase tracking-wider text-center mb-2 flex flex-col items-center gap-1">
                  <svg className="w-4 h-4 text-slate-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path strokeLinecap="round" strokeLinejoin="round" strokeWidth="2" d="M8 9l4-4 4 4m0 6l-4 4-4-4" />
                  </svg>
                  <span>Floor</span>
                </div>
                
                {/* Vertical elevator alignment - Floor 5 (highest) down to Floor 1 (lowest) */}
                <div className="flex-1 flex flex-col justify-around gap-2 w-16">
                  {floors.map((floorNum) => {
                    const isActive = activeFloor === floorNum;
                    const floorRate = floorsUtilizationRates[floorNum] || 0;
                    
                    // Color indication for individual floor load status
                    let floorStatusColor = "bg-emerald-500";
                    if (floorRate > 30 && floorRate <= 50) floorStatusColor = "bg-yellow-400";
                    if (floorRate > 50 && floorRate <= 70) floorStatusColor = "bg-orange-500";
                    if (floorRate > 70 && floorRate < 100) floorStatusColor = "bg-red-500";
                    if (floorRate >= 100) floorStatusColor = "bg-purple-600";

                    return (
                      <button
                        key={floorNum}
                        onClick={() => setActiveFloor(floorNum)}
                        className={`group relative flex flex-col items-center justify-center py-2.5 rounded-xl border text-center transition-all ${
                          isActive
                            ? 'bg-indigo-600 border-indigo-600 text-white shadow-md shadow-indigo-100 scale-105 z-10'
                            : 'bg-white hover:bg-slate-100 border-slate-200 text-slate-700'
                        }`}
                      >
                        <span className="text-[10px] font-semibold uppercase tracking-tight">Lvl</span>
                        <span className="text-lg font-black leading-none">{floorNum}</span>
                        
                        {/* Floor Capacity utilization percentage indicator */}
                        <div className="mt-1.5 flex items-center gap-1">
                          <span className={`w-1.5 h-1.5 rounded-full ${floorStatusColor}`}></span>
                          <span className={`text-[9px] font-extrabold ${isActive ? 'text-indigo-200' : 'text-slate-500'}`}>
                            {floorRate}%
                          </span>
                        </div>

                        {/* Tooltip description of the floor */}
                        <div className="absolute left-full ml-3 px-2 py-1 bg-slate-900 text-white text-[10px] rounded shadow-lg opacity-0 group-hover:opacity-100 transition-opacity whitespace-nowrap z-50 pointer-events-none">
                          Level {floorNum} Space (100 Bins) &bull; {floorRate}% Active load
                        </div>
                      </button>
                    );
                  })}
                </div>
                <div className="mt-2 text-[8px] font-bold text-slate-400 text-center uppercase">
                  Elevator
                </div>
              </div>

              {/* 100 BINS MATRIX VISUALIZER */}
              <div className="flex-1 flex flex-col justify-center items-center overflow-auto">
                <div className="w-full max-w-[560px] select-none">
                  
                  {/* Column Headers: 1 to 10 */}
                  <div className="grid grid-cols-11 mb-2 text-center">
                    <div className="text-xs font-bold text-slate-400 flex items-center justify-center">R / C</div>
                    {Array.from({ length: 10 }).map((_, i) => (
                      <div key={i} className="text-xs font-black text-slate-500">{String(i + 1).padStart(2, '0')}</div>
                    ))}
                  </div>

                  {/* Grid Rows: A to J */}
                  {['A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J'].map((rowLetter) => {
                    return (
                      <div key={rowLetter} className="grid grid-cols-11 gap-1.5 items-center mb-1.5">
                        
                        {/* Row Letter Header */}
                        <div className="text-xs font-black text-slate-500 text-center">{rowLetter}</div>

                        {/* 10 Grid Bin Cells per row */}
                        {Array.from({ length: 10 }).map((_, colIndex) => {
                          const binId = `${rowLetter}-${(colIndex + 1).toString().padStart(2, '0')}`;
                          const bin = filteredBins.find(b => b.id === binId);
                          const pct = bin ? bin.utilizationPct : 0;
                          const match = bin ? bin.isMatched : true;
                          
                          const colorMeta = getUtilThreshold(pct);

                          return (
                            <div
                              key={binId}
                              onClick={() => bin && selectAndFocusBin(bin.id)}
                              className={`aspect-square rounded-lg border flex flex-col justify-between p-1 transition-all cursor-pointer relative ${colorMeta.color} ${
                                selectedBinId === binId ? 'ring-4 ring-indigo-500 scale-105 z-10 border-indigo-500 shadow-lg shadow-indigo-100' : ''
                              } ${!match ? 'opacity-20 hover:opacity-100' : 'opacity-100'}`}
                            >
                              {/* Bin ID display */}
                              <span className="text-[8px] font-black tracking-tighter opacity-80 text-left">
                                {binId}
                              </span>

                              {/* Percentage utilization display */}
                              <span className="text-[10px] font-bold text-right leading-none">
                                {Math.round(pct)}%
                              </span>

                              {/* Hover tooltip */}
                              <div className="absolute bottom-full left-1/2 -translate-x-1/2 mb-2 hidden hover:block pointer-events-none bg-slate-900 text-white text-[10px] p-2 rounded shadow-xl whitespace-nowrap z-50">
                                <p className="font-bold">Level {activeFloor} &bull; Bin {binId}</p>
                                <p>Occupied: {bin?.currentVolume} / {bin?.maxVolume} m³</p>
                                <p>Utilization: {pct.toFixed(1)}%</p>
                                <p>Items count: {bin?.items.length || 0}</p>
                              </div>
                            </div>
                          );
                        })}
                      </div>
                    );
                  })}
                </div>

                {/* Responsive tips & context information */}
                <div className="text-center mt-4 text-[11px] text-slate-400 bg-white py-2 px-4 rounded-xl border border-slate-200 max-w-sm">
                  💡 Tip: Click on any elevator floor level index (1-5) on the left to swap levels instantly. Bins and configurations are independent.
                </div>
              </div>

            </div>
          </div>
        </section>

        {/* RIGHT COLUMN: Inspector Sidebar & Forms (Col span: 4) */}
        <section className="lg:col-span-4 flex flex-col gap-6">

          {/* SECTION 1: Selected Bin Inspector & Action Hub */}
          <div className="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm flex flex-col">
            <div className="flex justify-between items-center border-b border-slate-100 pb-3 mb-4">
              <div className="flex items-center gap-2">
                <span className="text-xs bg-indigo-600 text-white px-2 py-0.5 rounded-md font-extrabold uppercase">Inspector</span>
                <span className="text-lg font-black text-slate-900">Bin L{activeFloor}-{selectedBin.id}</span>
              </div>
              <span className={`text-xs px-2.5 py-1 rounded-full font-bold border ${getUtilThreshold((selectedBin.currentVolume / selectedBin.maxVolume) * 100).badge}`}>
                {getUtilThreshold((selectedBin.currentVolume / selectedBin.maxVolume) * 100).label}
              </span>
            </div>

            {/* Progress Bar Visual */}
            <div className="mb-4 bg-slate-50 p-3 rounded-xl border border-slate-100">
              <div className="flex justify-between text-xs text-slate-500 font-bold mb-1.5">
                <span>Capacity Utilized</span>
                <span className="text-slate-800">
                  {selectedBin.currentVolume} / {selectedBin.maxVolume} m³ ({Math.round((selectedBin.currentVolume / selectedBin.maxVolume) * 100)}%)
                </span>
              </div>
              <div className="w-full bg-slate-200 rounded-full h-3.5 overflow-hidden border border-slate-300">
                <div 
                  className={`h-full transition-all duration-500 ${
                    getUtilThreshold((selectedBin.currentVolume / selectedBin.maxVolume) * 100).color.split(' ')[0]
                  }`} 
                  style={{ width: `${Math.min((selectedBin.currentVolume / selectedBin.maxVolume) * 100, 100)}%` }}
                ></div>
              </div>
            </div>

            {/* Stored Items List */}
            <div className="mb-4">
              <h3 className="text-xs font-bold text-slate-400 uppercase tracking-wider mb-2">Stored Products ({selectedBin.items.length})</h3>
              {selectedBin.items.length === 0 ? (
                <div className="border border-dashed border-slate-200 py-6 px-4 rounded-xl text-center text-slate-400 text-xs">
                  This bin is empty on Floor {activeFloor}. Put away products below to occupy space.
                </div>
              ) : (
                <div className="space-y-2 max-h-[160px] overflow-y-auto pr-1">
                  {selectedBin.items.map((item) => (
                    <div key={item.id} className="flex justify-between items-center p-2.5 bg-slate-50 hover:bg-slate-100 border border-slate-150 rounded-xl transition-all">
                      <div>
                        <div className="text-xs font-bold text-slate-900">{item.productName}</div>
                        <div className="text-[10px] text-slate-500 font-mono">SKU: {item.sku} &bull; Qty: {item.quantity} ({item.totalVolume} m³)</div>
                      </div>
                      <button
                        onClick={() => handleRemoveItem(selectedBin.id, item.id)}
                        className="text-slate-400 hover:text-rose-600 p-1 rounded-md hover:bg-rose-50 transition-colors"
                        title="Remove product"
                      >
                        <svg className="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                          <path strokeLinecap="round" strokeLinejoin="round" strokeWidth="2" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16" />
                        </svg>
                      </button>
                    </div>
                  ))}
                </div>
              )}
            </div>

            {/* Quick Actions (Modify Max Capacity or Clear Bin) */}
            <div className="grid grid-cols-2 gap-2 mt-2 pt-3 border-t border-slate-100">
              <div>
                <label className="text-[10px] text-slate-400 font-bold block mb-1">Max Capacity (m³)</label>
                <input
                  type="number"
                  min="1"
                  value={selectedBin.maxVolume}
                  onChange={(e) => handleUpdateCapacity(selectedBin.id, e.target.value)}
                  className="w-full px-2.5 py-1 text-xs border border-slate-200 rounded-lg outline-none focus:ring-1 focus:ring-indigo-500"
                />
              </div>
              <div className="flex flex-col justify-end">
                <button
                  disabled={selectedBin.items.length === 0}
                  onClick={() => handleClearBin(selectedBin.id)}
                  className="w-full bg-slate-100 hover:bg-rose-50 hover:text-rose-700 text-slate-600 disabled:opacity-50 disabled:hover:bg-slate-100 disabled:hover:text-slate-600 border border-slate-200 py-1.5 rounded-lg text-xs font-bold transition-all"
                >
                  Clear All Items
                </button>
              </div>
            </div>
          </div>

          {/* SECTION 2: Putaway Put / Inward Intake Workspace */}
          <div className="bg-slate-900 text-white p-6 rounded-2xl border border-slate-800 shadow-xl relative overflow-hidden">
            
            {/* Background design elements */}
            <div className="absolute right-0 top-0 w-32 h-32 bg-indigo-500/10 rounded-full blur-3xl pointer-events-none"></div>

            <div className="flex items-center gap-2 mb-4">
              <div className="p-1.5 bg-indigo-500 rounded-lg">
                <svg className="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path strokeLinecap="round" strokeLinejoin="round" strokeWidth="2" d="M19 14l-7 7m0 0l-7-7m7 7V3" />
                </svg>
              </div>
              <h2 className="text-base font-bold">Putaway Workspace (Level {activeFloor})</h2>
            </div>

            <form onSubmit={handlePutawaySubmit} className="space-y-3.5">
              
              {/* Bin Selection Dropdown / Quick Input */}
              <div className="grid grid-cols-2 gap-3">
                <div>
                  <label className="block text-[11px] font-bold text-slate-400 mb-1">Target Bin ID</label>
                  <select
                    value={putawayBinId}
                    onChange={(e) => {
                      setPutawayBinId(e.target.value);
                      setSelectedBinId(e.target.value);
                    }}
                    className="w-full bg-slate-800 text-white text-xs border border-slate-700 rounded-xl px-3 py-2.5 focus:ring-2 focus:ring-indigo-500 outline-none"
                  >
                    {bins.map(b => (
                      <option key={b.id} value={b.id}>{b.id} ({Math.round((b.currentVolume / b.maxVolume)*100)}% filled)</option>
                    ))}
                  </select>
                </div>

                <div>
                  <label className="block text-[11px] font-bold text-slate-400 mb-1">Product SKU</label>
                  <input
                    type="text"
                    required
                    placeholder="e.g. SKU-1234"
                    value={sku}
                    onChange={(e) => setSku(e.target.value)}
                    className="w-full bg-slate-800 text-white text-xs border border-slate-700 rounded-xl px-3 py-2.5 focus:ring-2 focus:ring-indigo-500 outline-none uppercase placeholder-slate-600"
                  />
                </div>
              </div>

              {/* Product Name */}
              <div>
                <label className="block text-[11px] font-bold text-slate-400 mb-1">Product Name</label>
                <input
                  type="text"
                  required
                  placeholder="Enter descriptive product title"
                  value={productName}
                  onChange={(e) => setProductName(e.target.value)}
                  className="w-full bg-slate-800 text-white text-xs border border-slate-700 rounded-xl px-3 py-2.5 focus:ring-2 focus:ring-indigo-500 outline-none placeholder-slate-600"
                />
              </div>

              {/* Quantity and Volume Metric */}
              <div className="grid grid-cols-2 gap-3">
                <div>
                  <label className="block text-[11px] font-bold text-slate-400 mb-1">Qty of Boxes</label>
                  <input
                    type="number"
                    min="1"
                    required
                    value={quantity}
                    onChange={(e) => setQuantity(parseInt(e.target.value) || 1)}
                    className="w-full bg-slate-800 text-white text-xs border border-slate-700 rounded-xl px-3 py-2.5 focus:ring-2 focus:ring-indigo-500 outline-none"
                  />
                </div>
                <div>
                  <label className="block text-[11px] font-bold text-slate-400 mb-1">Vol / Box (m³)</label>
                  <input
                    type="number"
                    step="0.1"
                    min="0.1"
                    required
                    value={unitVolume}
                    onChange={(e) => setUnitVolume(parseFloat(e.target.value) || 1)}
                    className="w-full bg-slate-800 text-white text-xs border border-slate-700 rounded-xl px-3 py-2.5 focus:ring-2 focus:ring-indigo-500 outline-none"
                  />
                </div>
              </div>

              {/* Volume summary warning */}
              <div className="bg-slate-800/80 p-3 rounded-xl border border-slate-700/60 text-[11px] text-slate-300 flex justify-between items-center">
                <span>Total space demand:</span>
                <span className="font-extrabold text-indigo-400 text-xs">{(quantity * unitVolume).toFixed(1)} m³</span>
              </div>

              {/* Submit button */}
              <button
                type="submit"
                className="w-full bg-indigo-600 hover:bg-indigo-500 active:bg-indigo-700 text-white font-extrabold text-xs py-3 rounded-xl transition-all shadow-lg shadow-indigo-900/30 flex items-center justify-center gap-2"
              >
                Putaway to L{activeFloor}-{putawayBinId}
              </button>
            </form>
          </div>

          {/* SECTION 3: Detailed Utilization Insights */}
          <div className="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm flex flex-col gap-3">
            <h3 className="text-xs font-bold text-slate-400 uppercase tracking-wider">Level {activeFloor} Capacity Distribution</h3>
            
            <div className="space-y-2">
              <div className="flex justify-between items-center text-xs text-slate-600">
                <span className="flex items-center gap-1.5 font-bold">
                  <span className="w-2.5 h-2.5 rounded-full bg-slate-200"></span> Empty Bins
                </span>
                <span className="font-semibold text-slate-900">{activeFloorStats.categoryCounts.empty} bins</span>
              </div>
              <div className="flex justify-between items-center text-xs text-slate-600">
                <span className="flex items-center gap-1.5 font-bold">
                  <span className="w-2.5 h-2.5 rounded-full bg-emerald-500"></span> 0 - 30% Low
                </span>
                <span className="font-semibold text-slate-900">{activeFloorStats.categoryCounts.low} bins</span>
              </div>
              <div className="flex justify-between items-center text-xs text-slate-600">
                <span className="flex items-center gap-1.5 font-bold">
                  <span className="w-2.5 h-2.5 rounded-full bg-yellow-400"></span> 30 - 50% Medium
                </span>
                <span className="font-semibold text-slate-900">{activeFloorStats.categoryCounts.medium} bins</span>
              </div>
              <div className="flex justify-between items-center text-xs text-slate-600">
                <span className="flex items-center gap-1.5 font-bold">
                  <span className="w-2.5 h-2.5 rounded-full bg-orange-500"></span> 50 - 70% High
                </span>
                <span className="font-semibold text-slate-900">{activeFloorStats.categoryCounts.high} bins</span>
              </div>
              <div className="flex justify-between items-center text-xs text-slate-600">
                <span className="flex items-center gap-1.5 font-bold">
                  <span className="w-2.5 h-2.5 rounded-full bg-red-500"></span> 70 - 90% Critical
                </span>
                <span className="font-semibold text-slate-900">{activeFloorStats.categoryCounts.critical} bins</span>
              </div>
              <div className="flex justify-between items-center text-xs text-slate-600">
                <span className="flex items-center gap-1.5 font-bold">
                  <span className="w-2.5 h-2.5 rounded-full bg-purple-600"></span> 100% Full
                </span>
                <span className="font-semibold text-slate-900">{activeFloorStats.categoryCounts.full} bins</span>
              </div>
            </div>
            
            <div className="pt-2 border-t border-slate-100 text-[11px] text-slate-400">
              Level {activeFloor} occupied space is <strong className="text-slate-800">{activeFloorStats.totalUsed} m³</strong> of <strong className="text-slate-800">{activeFloorStats.totalMax} m³</strong>.
            </div>
          </div>
          
        </section>
      </main>

      {/* Footer bar */}
      <footer className="bg-slate-900 text-slate-400 border-t border-slate-800 text-center py-4 text-xs mt-auto">
        &copy; {new Date().getFullYear()} Shipia SaaS Inc. &bull; Secure Multi-Floor Real-time Cloud Warehouse Layout Mapper. All Rights Reserved.
      </footer>
    </div>
  );
}