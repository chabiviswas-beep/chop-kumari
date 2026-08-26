import React, { useState } from 'react';
import { Sparkles, Maximize2, X, ZoomIn, Download, ExternalLink, ShoppingBag, Info } from 'lucide-react';
import { motion, AnimatePresence } from 'motion/react';

interface MenuSectionProps {
  onOpenMenuModal?: () => void;
}

export const MenuSection: React.FC<MenuSectionProps> = ({ onOpenMenuModal }) => {
  const [isFullscreen, setIsFullscreen] = useState(false);
  const [activeCategoryTab, setActiveCategoryTab] = useState<string>('all');
  const [viewMode, setViewMode] = useState<'responsive' | 'board'>('responsive');

  // Categories extracted from uploaded shop menu board image
  const menuCategories = [
    {
      id: "veg",
      title: "VEG CHOP & CUTLET",
      color: "from-emerald-600 to-green-500",
      textColor: "text-emerald-400",
      bgBadge: "bg-emerald-600/90 text-stone-950 font-extrabold",
      items: [
        { name: "Potato Cheese Ball (3 Pc)", price: "₹ 129" },
        { name: "Dahi Ke Sholey (4 Pc)", price: "₹ 115" },
        { name: "Paneer Savoury (4 Pc)", price: "₹ 138" },
        { name: "Corn Paneer Stick (2 Pc)", price: "₹ 128" },
      ]
    },
    {
      id: "mutton",
      title: "MUTTON CHOP & CUTLET",
      color: "from-red-600 to-rose-600",
      textColor: "text-red-400",
      bgBadge: "bg-red-600/90 text-stone-950 font-extrabold",
      items: [
        { name: "Jumbo Egg Mutton Devil", price: "₹ 145" },
        { name: "Mutton Laddu (4 Pc)", price: "₹ 170" },
        { name: "Lucious Mutton Cutlet", price: "₹ 167" },
      ]
    },
    {
      id: "fish_hybrid",
      title: "FISH CHOP & HYBRID",
      color: "from-amber-500 to-yellow-500",
      textColor: "text-amber-400",
      bgBadge: "bg-yellow-400 text-stone-950 font-extrabold",
      items: [
        { name: "Prawn Chicken Cocktail", price: "₹ 129" },
        { name: "Chop Popcorn (6 Pc) (Chicken & Fish)", price: "₹ 150" },
      ]
    },
    {
      id: "fish",
      title: "FISH CHOP & CUTLET",
      color: "from-yellow-500 to-amber-500",
      textColor: "text-yellow-400",
      bgBadge: "bg-yellow-400 text-stone-950 font-extrabold",
      items: [
        { name: "Rui Macher Chop (2 Pc)", price: "₹ 140" },
        { name: "Fusion Fish Fry Vetki (2 Pc)", price: "₹ 240" },
        { name: "Murmure Fish Finger Vetki (4 Pc)", price: "₹ 190" },
        { name: "Prawn Lolipop (5 Pc)", price: "₹ 198" },
        { name: "Fish Ala Kiev (2 Pc)", price: "₹ 199" },
      ]
    },
    {
      id: "chicken",
      title: "CHICKEN CHOP & CUTLET",
      color: "from-stone-200 to-amber-100",
      textColor: "text-amber-100",
      bgBadge: "bg-stone-100 text-stone-950 font-extrabold",
      items: [
        { name: "Crunchy Egg Chicken Devil (3 Pc)", price: "₹ 140" },
        { name: "Chicken Lolychop (3 Pc)", price: "₹ 150" },
        { name: "Crispy Chicken Kulfi (4 Pc)", price: "₹ 160" },
        { name: "Cheesy Chicken Delish (2 Pc)", price: "₹ 192" },
        { name: "Chicken Ala Kiev (2 Pc)", price: "₹ 195" },
      ]
    },
    {
      id: "full_tummy",
      title: "FULL TUMMY",
      color: "from-emerald-500 to-teal-500",
      textColor: "text-emerald-400",
      bgBadge: "bg-emerald-500 text-stone-950 font-extrabold",
      items: [
        { name: "Paratha (2 Pc) With Chicken Kosha (3 Pc) & Sweet", price: "₹ 175" },
        { name: "Fried Rice With Chicken Kosha (3 Pc) & Sweet", price: "₹ 215" },
        { name: "Fried Rice (Full Plate)", price: "₹ 140" },
        { name: "Chicken Kosha (3 Pc)", price: "₹ 120" },
      ]
    },
    {
      id: "moglai",
      title: "MOGLAI PARATHA",
      color: "from-yellow-400 to-amber-500",
      textColor: "text-yellow-400",
      bgBadge: "bg-yellow-400 text-stone-950 font-extrabold",
      items: [
        { name: "Veg Moglai Paratha", price: "₹ 100" },
        { name: "Single Egg Moglai Paratha", price: "₹ 110" },
        { name: "Double Egg Moglai Paratha (Egg Wrap)", price: "₹ 120" },
        { name: "Chicken Moglai Paratha", price: "₹ 160" },
        { name: "Fish Moglai Paratha", price: "₹ 180" },
        { name: "Mutton Moglai Paratha", price: "₹ 200" },
        { name: "Chicken Kosha (2 Pc) [Add On]", price: "₹ 80" },
      ]
    },
    {
      id: "sub",
      title: "SUB SANDWICH",
      color: "from-green-500 to-emerald-600",
      textColor: "text-emerald-300",
      bgBadge: "bg-green-500 text-stone-950 font-extrabold",
      items: [
        { name: "Chicken Tikka Sub", price: "₹ 155" },
        { name: "Egg & Mayo Sub", price: "₹ 120" },
        { name: "Veg Sub", price: "₹ 110" },
      ]
    },
    {
      id: "dessert",
      title: "DESSERT",
      color: "from-rose-500 to-red-600",
      textColor: "text-red-400",
      bgBadge: "bg-red-600 text-stone-950 font-extrabold",
      items: [
        { name: "Choco Vannila Icecream", price: "₹ 85" },
        { name: "Hot Gulab Jamoon With Vannila Icecream", price: "₹ 80" },
      ]
    },
    {
      id: "refreshment",
      title: "REFRESHMENT",
      color: "from-stone-200 to-stone-400",
      textColor: "text-stone-200",
      bgBadge: "bg-stone-200 text-stone-950 font-extrabold",
      items: [
        { name: "Tea (Milk/ Black)", price: "₹ 30" },
        { name: "Black Coffee", price: "₹ 50" },
        { name: "Milk Coffee", price: "₹ 60" },
        { name: "Nimbu Shikanji", price: "₹ 60" },
        { name: "Fresh Lime Soda", price: "₹ 60" },
        { name: "Masala Cold Drinks", price: "₹ 75" },
        { name: "Gholmal", price: "₹ 100" },
        { name: "Virgin Mojito", price: "₹ 100" },
        { name: "Cold Coffee With Icecream", price: "₹ 130" },
      ]
    }
  ];

  const filteredCategories = activeCategoryTab === 'all' 
    ? menuCategories 
    : menuCategories.filter(cat => cat.id === activeCategoryTab);

  return (
    <section id="menu" className="relative py-12 md:py-24 bg-stone-950/70 backdrop-blur-[2px] border-t border-amber-900/30 overflow-hidden">
      
      {/* Background Subtle Accent Gradients */}
      <div className="absolute top-0 right-1/3 w-96 h-96 bg-amber-600/5 rounded-full blur-3xl pointer-events-none" />
      <div className="absolute bottom-0 left-1/3 w-96 h-96 bg-emerald-600/5 rounded-full blur-3xl pointer-events-none" />

      <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
        
        {/* Section Header */}
        <div className="text-center max-w-3xl mx-auto mb-8 md:mb-10">
          <div className="inline-flex items-center space-x-2 px-3.5 py-1 rounded-full bg-amber-950/90 border border-amber-600/40 text-amber-300 text-xs uppercase tracking-[0.2em] font-serif mb-3">
            <Sparkles size={14} className="text-amber-400 animate-pulse" />
            <span>AUTHENTIC SHOP MENU BOARD</span>
          </div>

          <h2 className="font-serif text-3xl sm:text-4xl md:text-5xl font-bold text-amber-100 tracking-tight">
            Menu Board
          </h2>

          <p className="mt-2 text-stone-300 font-serif text-xs sm:text-sm md:text-base leading-relaxed px-2">
            Our official shop menu board showcasing Mrs Chop Kumari's handcrafted Bengali chops, Moglai parathas, subs, desserts & refreshments.
          </p>
        </div>

        {/* MAIN MENU BOARD CONTAINER */}
        <div className="relative rounded-2xl border-2 border-amber-700/40 bg-black p-3 sm:p-5 shadow-2xl shadow-black/80">
          
          {/* Top Bar Controls */}
          <div className="flex flex-col sm:flex-row items-stretch sm:items-center justify-between pb-3 mb-4 border-b border-amber-900/40 gap-3 text-xs font-serif">
            
            <div className="flex items-center space-x-2 text-amber-400">
              <span className="w-2.5 h-2.5 rounded-full bg-amber-400 animate-pulse flex-shrink-0" />
              <span className="font-semibold tracking-wider text-amber-200 text-xs sm:text-sm">
                OFFICIAL SHOP MENU BOARD • MRS CHOP KUMARI
              </span>
            </div>

            <div className="flex items-center justify-between sm:justify-end space-x-2">
              
              {/* Mobile View Mode Switcher */}
              <div className="inline-flex rounded-lg bg-stone-900 p-1 border border-amber-800/40">
                <button
                  onClick={() => setViewMode('responsive')}
                  className={`px-2.5 py-1 rounded-md text-[11px] sm:text-xs font-medium transition-colors ${
                    viewMode === 'responsive'
                      ? 'bg-amber-500 text-stone-950 font-bold'
                      : 'text-stone-400 hover:text-amber-200'
                  }`}
                >
                  📱 Mobile View
                </button>
                <button
                  onClick={() => setViewMode('board')}
                  className={`px-2.5 py-1 rounded-md text-[11px] sm:text-xs font-medium transition-colors ${
                    viewMode === 'board'
                      ? 'bg-amber-500 text-stone-950 font-bold'
                      : 'text-stone-400 hover:text-amber-200'
                  }`}
                >
                  📜 Wide Board
                </button>
              </div>

              <button
                onClick={() => setIsFullscreen(true)}
                className="inline-flex items-center space-x-1 px-2.5 py-1.5 rounded-lg bg-amber-950/80 border border-amber-600/50 text-amber-300 hover:text-amber-100 hover:bg-amber-900 transition-colors"
                title="Fullscreen Zoom"
              >
                <ZoomIn size={14} />
                <span className="hidden xs:inline">Zoom</span>
              </button>

              {onOpenMenuModal && (
                <button
                  onClick={onOpenMenuModal}
                  className="inline-flex items-center space-x-1 px-3 py-1.5 rounded-lg bg-gradient-to-r from-amber-600 to-amber-700 text-stone-950 font-semibold hover:from-amber-500 hover:to-amber-600 transition-all shadow-md text-xs"
                >
                  <ShoppingBag size={14} />
                  <span>Order</span>
                </button>
              )}
            </div>
          </div>

          {/* Quick Category Filter Pills for Mobile */}
          <div className="flex items-center space-x-1.5 overflow-x-auto pb-3 mb-4 scrollbar-none text-[11px] sm:text-xs font-serif">
            <button
              onClick={() => setActiveCategoryTab('all')}
              className={`px-3 py-1 rounded-full whitespace-nowrap transition-colors border ${
                activeCategoryTab === 'all'
                  ? 'bg-amber-500 border-amber-400 text-stone-950 font-bold'
                  : 'bg-stone-900 border-stone-800 text-stone-300 hover:border-amber-600/40'
              }`}
            >
              All Categories ({menuCategories.length})
            </button>
            {menuCategories.map((cat) => (
              <button
                key={cat.id}
                onClick={() => setActiveCategoryTab(cat.id)}
                className={`px-3 py-1 rounded-full whitespace-nowrap transition-colors border ${
                  activeCategoryTab === cat.id
                    ? 'bg-amber-500 border-amber-400 text-stone-950 font-bold'
                    : 'bg-stone-900 border-stone-800 text-stone-300 hover:border-amber-600/40'
                }`}
              >
                {cat.title}
              </button>
            ))}
          </div>

          {/* VIEW MODE 1: RESPONSIVE MOBILE-FRIENDLY GRID CARDS (Default for mobile & adaptable) */}
          {viewMode === 'responsive' && (
            <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-3 sm:gap-4 font-sans">
              {filteredCategories.map((cat) => (
                <div 
                  key={cat.id} 
                  className="bg-stone-900/90 border border-stone-800 rounded-xl p-3.5 sm:p-4 hover:border-amber-700/50 transition-all flex flex-col justify-between shadow-lg"
                >
                  <div>
                    <div className="flex items-center justify-between mb-3 border-b border-stone-800 pb-2">
                      <span className={`px-2.5 py-1 rounded text-[11px] sm:text-xs tracking-wider uppercase ${cat.bgBadge}`}>
                        {cat.title}
                      </span>
                      <span className="text-[10px] text-amber-400/70 font-mono">
                        {cat.items.length} Items
                      </span>
                    </div>

                    <ul className="space-y-2 text-xs sm:text-sm">
                      {cat.items.map((item, idx) => (
                        <li 
                          key={idx} 
                          className="flex justify-between items-baseline group border-b border-stone-800/40 pb-1.5 last:border-none"
                        >
                          <span className="text-stone-200 group-hover:text-amber-100 transition-colors pr-2 leading-tight">
                            {item.name}
                          </span>
                          <span className="text-amber-400 font-bold font-mono whitespace-nowrap">
                            {item.price}
                          </span>
                        </li>
                      ))}
                    </ul>
                  </div>

                  {onOpenMenuModal && (
                    <button
                      onClick={onOpenMenuModal}
                      className="mt-4 w-full py-1.5 rounded-lg bg-stone-950 border border-amber-700/40 text-amber-300 hover:bg-amber-950 hover:text-amber-100 text-xs font-serif transition-colors text-center"
                    >
                      View & Order {cat.title}
                    </button>
                  )}
                </div>
              ))}
            </div>
          )}

          {/* VIEW MODE 2: AUTHENTIC WIDE MENU BOARD FORMAT (Horizontal Scrollable) */}
          {viewMode === 'board' && (
            <div className="overflow-x-auto scrollbar-thin scrollbar-thumb-amber-800 scrollbar-track-stone-900 pb-2">
              
              {/* Wide Board Graphic Canvas replicating the uploaded menu image perfectly in 1 line */}
              <div className="min-w-[1150px] bg-[radial-gradient(ellipse_at_top,_var(--tw-gradient-stops))] from-stone-900 via-black to-stone-950 p-6 rounded-xl border border-stone-800 text-amber-100 font-sans relative">
                
                {/* Top Watermark / Outer Board Border */}
                <div className="absolute inset-1.5 rounded-lg border border-amber-700/20 pointer-events-none" />

                {/* 4 Column Layout Matching exact wide uploaded picture layout */}
                <div className="grid grid-cols-12 gap-5 relative z-10">
                  
                  {/* Column 1: Veg Chop & Cutlet, Mutton Chop, Fish Chop & Hybrid (3 Cols) */}
                  <div className="col-span-3 space-y-5">
                    
                    {/* Category 1: VEG CHOP & CUTLET */}
                    <div>
                      <div className="inline-block px-3 py-1 rounded bg-emerald-600/90 text-stone-950 font-extrabold text-xs tracking-wider uppercase mb-2 shadow">
                        VEG CHOP & CUTLET
                      </div>
                      <ul className="space-y-1.5 text-xs">
                        {menuCategories[0].items.map((item, idx) => (
                          <li key={idx} className="flex justify-between items-baseline text-stone-200">
                            <span className="font-medium">{item.name}</span>
                            <span className="text-amber-400 font-bold ml-2">{item.price}</span>
                          </li>
                        ))}
                      </ul>
                    </div>

                    {/* Category 2: MUTTON CHOP & CUTLET */}
                    <div className="pt-2">
                      <div className="inline-block px-3 py-1 rounded bg-red-600/90 text-stone-950 font-extrabold text-xs tracking-wider uppercase mb-2 shadow">
                        MUTTON CHOP & CUTLET
                      </div>
                      <ul className="space-y-1.5 text-xs">
                        {menuCategories[1].items.map((item, idx) => (
                          <li key={idx} className="flex justify-between items-baseline text-rose-100">
                            <span className="font-medium">{item.name}</span>
                            <span className="text-amber-400 font-bold ml-2">{item.price}</span>
                          </li>
                        ))}
                      </ul>
                    </div>

                    {/* Category 3: FISH CHOP & HYBRID */}
                    <div className="pt-2">
                      <div className="inline-block px-3 py-1 rounded bg-yellow-400 text-stone-950 font-extrabold text-xs tracking-wider uppercase mb-2 shadow">
                        FISH CHOP & HYBRID
                      </div>
                      <ul className="space-y-1.5 text-xs">
                        {menuCategories[2].items.map((item, idx) => (
                          <li key={idx} className="flex justify-between items-baseline text-stone-200">
                            <span className="font-medium">{item.name}</span>
                            <span className="text-amber-400 font-bold ml-2">{item.price}</span>
                          </li>
                        ))}
                      </ul>
                    </div>

                  </div>

                  {/* Column 2: Fish Chop & Cutlet, Chicken Chop & Cutlet (3 Cols) */}
                  <div className="col-span-3 space-y-5">
                    
                    {/* Category 4: FISH CHOP & CUTLET */}
                    <div>
                      <div className="inline-block px-3 py-1 rounded bg-yellow-400 text-stone-950 font-extrabold text-xs tracking-wider uppercase mb-2 shadow">
                        FISH CHOP & CUTLET
                      </div>
                      <ul className="space-y-1.5 text-xs">
                        {menuCategories[3].items.map((item, idx) => (
                          <li key={idx} className="flex justify-between items-baseline text-stone-200">
                            <span className="font-medium">{item.name}</span>
                            <span className="text-amber-400 font-bold ml-2">{item.price}</span>
                          </li>
                        ))}
                      </ul>
                    </div>

                    {/* Category 5: CHICKEN CHOP & CUTLET */}
                    <div className="pt-2">
                      <div className="inline-block px-3 py-1 rounded bg-stone-100 text-stone-950 font-extrabold text-xs tracking-wider uppercase mb-2 shadow">
                        CHICKEN CHOP & CUTLET
                      </div>
                      <ul className="space-y-1.5 text-xs">
                        {menuCategories[4].items.map((item, idx) => (
                          <li key={idx} className="flex justify-between items-baseline text-stone-200">
                            <span className="font-medium">{item.name}</span>
                            <span className="text-amber-400 font-bold ml-2">{item.price}</span>
                          </li>
                        ))}
                      </ul>
                    </div>

                  </div>

                  {/* Column 3: Full Tummy, Moglai Paratha (3.5 Cols) */}
                  <div className="col-span-3.5 space-y-5 border-l border-stone-800/80 pl-4">
                    
                    {/* Category 6: FULL TUMMY */}
                    <div>
                      <div className="inline-block px-3 py-1 rounded bg-emerald-500 text-stone-950 font-extrabold text-xs tracking-wider uppercase mb-2 shadow">
                        FULL TUMMY
                      </div>
                      <ul className="space-y-1.5 text-xs">
                        {menuCategories[5].items.map((item, idx) => (
                          <li key={idx} className="flex justify-between items-baseline text-stone-200">
                            <span className="font-medium pr-2">{item.name}</span>
                            <span className="text-amber-400 font-bold">{item.price}</span>
                          </li>
                        ))}
                      </ul>
                    </div>

                    {/* Category 7: MOGLAI PARATHA */}
                    <div className="pt-1">
                      <div className="inline-block px-3 py-1 rounded bg-yellow-400 text-stone-950 font-extrabold text-xs tracking-wider uppercase mb-2 shadow">
                        MOGLAI PARATHA
                      </div>
                      <ul className="space-y-1.5 text-xs">
                        {menuCategories[6].items.map((item, idx) => (
                          <li key={idx} className="flex justify-between items-baseline text-stone-200">
                            <span className="font-medium">{item.name}</span>
                            <span className="text-amber-400 font-bold ml-2">{item.price}</span>
                          </li>
                        ))}
                      </ul>
                    </div>

                  </div>

                  {/* Column 4: Sub Sandwich, Dessert, Refreshment + Logo (2.5 Cols) */}
                  <div className="col-span-2.5 space-y-4 border-l border-stone-800/80 pl-4 flex flex-col justify-between">
                    
                    <div className="space-y-4">
                      {/* Category 8: SUB SANDWICH */}
                      <div>
                        <div className="inline-block px-2.5 py-0.5 rounded bg-green-500 text-stone-950 font-extrabold text-[11px] tracking-wider uppercase mb-1.5 shadow">
                          SUB SANDWICH
                        </div>
                        <ul className="space-y-1 text-xs">
                          {menuCategories[7].items.map((item, idx) => (
                            <li key={idx} className="flex justify-between items-baseline text-stone-200">
                              <span>{item.name}</span>
                              <span className="text-amber-400 font-bold ml-1">{item.price}</span>
                            </li>
                          ))}
                        </ul>
                      </div>

                      {/* Category 9: DESSERT */}
                      <div>
                        <div className="inline-block px-2.5 py-0.5 rounded bg-red-600 text-stone-950 font-extrabold text-[11px] tracking-wider uppercase mb-1.5 shadow">
                          DESSERT
                        </div>
                        <ul className="space-y-1 text-xs">
                          {menuCategories[8].items.map((item, idx) => (
                            <li key={idx} className="flex justify-between items-baseline text-rose-200">
                              <span>{item.name}</span>
                              <span className="text-amber-400 font-bold ml-1">{item.price}</span>
                            </li>
                          ))}
                        </ul>
                      </div>

                      {/* Category 10: REFRESHMENT */}
                      <div>
                        <div className="inline-block px-2.5 py-0.5 rounded bg-stone-200 text-stone-950 font-extrabold text-[11px] tracking-wider uppercase mb-1.5 shadow">
                          REFRESHMENT
                        </div>
                        <ul className="space-y-1 text-xs">
                          {menuCategories[9].items.map((item, idx) => (
                            <li key={idx} className="flex justify-between items-baseline text-stone-200">
                              <span>{item.name}</span>
                              <span className="text-amber-400 font-bold ml-1">{item.price}</span>
                            </li>
                          ))}
                        </ul>
                      </div>
                    </div>

                    {/* Mrs Chop Kumari Logo Circle */}
                    <div className="pt-2 flex flex-col items-center text-center">
                      <div className="w-16 h-16 rounded-full bg-amber-400 border-2 border-stone-900 p-1 flex items-center justify-center shadow-lg">
                        <div className="w-full h-full rounded-full border border-stone-950/40 flex flex-col items-center justify-center bg-yellow-400 text-stone-950">
                          <span className="font-serif italic text-[9px] font-bold">Mrs.</span>
                          <span className="font-serif font-black text-[10px] uppercase leading-none">Chop Kumari</span>
                        </div>
                      </div>
                      <span className="text-[10px] text-amber-400/80 font-serif italic mt-1">Hakimpara, Siliguri</span>
                    </div>

                  </div>

                </div>

              </div>
            </div>
          )}

          {/* Hint Footer */}
          <div className="mt-4 flex flex-col sm:flex-row items-center justify-between text-xs text-amber-400/70 font-serif gap-2 px-1">
            <div className="flex items-center space-x-1.5 text-center sm:text-left">
              <Info size={14} className="text-amber-400 flex-shrink-0" />
              <span>Tap categories above to filter, or switch to <strong>Wide Board</strong> for original shop sign format.</span>
            </div>
            <span>All prices are inclusive of taxes</span>
          </div>

        </div>

      </div>

      {/* FULLSCREEN LIGHTBOX MODAL */}
      <AnimatePresence>
        {isFullscreen && (
          <motion.div
            initial={{ opacity: 0 }}
            animate={{ opacity: 1 }}
            exit={{ opacity: 0 }}
            className="fixed inset-0 z-50 bg-black/95 backdrop-blur-md p-3 sm:p-6 flex flex-col justify-between overflow-y-auto"
          >
            {/* Modal Header */}
            <div className="flex items-center justify-between pb-3 border-b border-amber-900/40 max-w-7xl mx-auto w-full gap-2">
              <div className="flex items-center space-x-2 sm:space-x-3 min-w-0">
                <div className="w-8 h-8 sm:w-9 sm:h-9 rounded-full bg-amber-400 flex items-center justify-center text-stone-950 font-serif font-bold text-xs flex-shrink-0">
                  MCK
                </div>
                <div className="min-w-0">
                  <h3 className="font-serif text-amber-100 font-bold text-sm sm:text-lg truncate">
                    Mrs Chop Kumari — Shop Menu Board
                  </h3>
                  <p className="text-[11px] sm:text-xs text-amber-400/70 font-serif truncate">
                    Hakimpara, Siliguri • Complete Price Board
                  </p>
                </div>
              </div>

              <div className="flex items-center space-x-2 flex-shrink-0">
                {onOpenMenuModal && (
                  <button
                    onClick={() => {
                      setIsFullscreen(false);
                      onOpenMenuModal();
                    }}
                    className="px-3 py-1.5 rounded-xl bg-amber-500 text-stone-950 font-serif font-semibold text-xs hover:bg-amber-400 transition-colors"
                  >
                    Order Online
                  </button>
                )}

                <button
                  onClick={() => setIsFullscreen(false)}
                  className="p-1.5 sm:p-2 rounded-full border border-amber-600/40 bg-stone-900 text-amber-300 hover:text-white hover:bg-amber-950 transition-colors"
                >
                  <X size={18} />
                </button>
              </div>
            </div>

            {/* Modal Center Content: Responsive Stacked Menu Board on Mobile / Wide on Desktop */}
            <div className="my-auto py-4 max-w-7xl mx-auto w-full">
              <div className="bg-gradient-to-b from-stone-900 via-stone-950 to-black p-4 sm:p-8 rounded-2xl border-2 border-amber-600/60 shadow-2xl overflow-x-auto">
                
                {/* Responsive Grid for Modal View */}
                <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4 sm:gap-6 font-sans">
                  {menuCategories.map((cat, cIdx) => (
                    <div key={cIdx} className="space-y-2 border-b sm:border-b-0 border-stone-800/60 pb-3 sm:pb-0">
                      <span className={`px-2.5 py-1 rounded text-xs uppercase tracking-wider block font-bold ${cat.bgBadge}`}>
                        {cat.title}
                      </span>
                      <ul className="space-y-1.5 text-xs sm:text-sm">
                        {cat.items.map((i, idx) => (
                          <li key={idx} className="flex justify-between border-b border-stone-800/40 pb-1 text-stone-200">
                            <span>{i.name}</span>
                            <span className="text-amber-400 font-bold font-mono ml-2">{i.price}</span>
                          </li>
                        ))}
                      </ul>
                    </div>
                  ))}
                </div>

              </div>
            </div>

            {/* Modal Footer */}
            <div className="text-center pt-2 text-xs text-amber-400/60 font-serif border-t border-amber-900/30 max-w-7xl mx-auto w-full">
              Tap Close or order button to return.
            </div>

          </motion.div>
        )}
      </AnimatePresence>

    </section>
  );
};

