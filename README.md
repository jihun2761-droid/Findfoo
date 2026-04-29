# Findfoo
Description of restaurant near by you
import { useEffect, useRef, useState } from "react";

export default function Home() { const [location, setLocation] = useState(null); const [restaurants, setRestaurants] = useState([]); const [selected, setSelected] = useState(null); const [menuData, setMenuData] = useState(null); const mapRef = useRef(null); const mapInstance = useRef(null);

useEffect(() => { const script = document.createElement("script"); script.src = https://maps.googleapis.com/maps/api/js?key=${process.env.NEXT_PUBLIC_GOOGLE_API_KEY}; script.async = true; document.body.appendChild(script); }, []);

useEffect(() => { navigator.geolocation.getCurrentPosition((pos) => { setLocation({ lat: pos.coords.latitude, lng: pos.coords.longitude }); }); }, []);

useEffect(() => { if (!location || !window.google) return;

mapInstance.current = new window.google.maps.Map(mapRef.current, { center: location, zoom: 15, }); new window.google.maps.Marker({ position: location, map: mapInstance.current, label: "Me", }); fetchRestaurants(); 

}, [location]);

const fetchRestaurants = async () => { const res = await fetch(/api/places?lat=${location.lat}&lng=${location.lng}); const data = await res.json();

setRestaurants(data.results || []); data.results.forEach((r) => { const marker = new window.google.maps.Marker({ position: { lat: r.geometry.location.lat, lng: r.geometry.location.lng, }, map: mapInstance.current, }); marker.addListener("click", () => handleSelect(r)); }); 

};

const handleSelect = async (restaurant) => { setSelected(restaurant);

// 🔥 실제 데이터 기반: Google Place Details 활용 const res = await fetch(`/api/menu?placeId=${restaurant.place_id}`); const data = await res.json(); setMenuData(data); 

};

return ( 

🌱 Smart Food Finder <div ref={mapRef} className="flex-1" /> {/* List */} <div className="p-4 max-h-60 overflow-y-auto bg-white"> {restaurants.map((r) => ( <div key={r.place_id} onClick={() => handleSelect(r)} className="p-3 border rounded mb-2 cursor-pointer" > <h2 className="font-semibold">{r.name}</h2> <p>⭐ {r.rating || "N/A"}</p> </div> ))} </div> {/* Detail Panel */} {selected && ( <div className="fixed bottom-0 left-0 right-0 bg-white p-4 border-t shadow-lg"> <h2 className="font-bold text-lg">{selected.name}</h2> <p>⭐ {selected.rating || "N/A"}</p> <p> Status: {selected.opening_hours?.open_now ? "🟢 Open" : "🔴 Closed"} </p> <h3 className="mt-2 font-semibold">🍜 Popular Menu (from reviews)</h3> {menuData ? ( <ul className="list-disc ml-4"> {menuData.items.map((item, i) => ( <li key={i}>{item}</li> ))} </ul> ) : ( <p>Loading...</p> )} </div> )} </div> 

); }

// ================= MENU API (REAL DATA APPROXIMATION) ================= // /app/api/menu/route.js

export async function GET(req) { const { searchParams } = new URL(req.url); const placeId = searchParams.get("placeId");

const apiKey = process.env.GOOGLE_API_KEY;

const res = await fetch( https://maps.googleapis.com/maps/api/place/details/json?place_id=${placeId}&fields=name,reviews,editorial_summary&key=${apiKey} );

const data = await res.json();

// 🔥 리뷰에서 메뉴 키워드 추출 (간단 버전) const reviews = data.result.reviews || [];

const keywords = [];

reviews.forEach((r) => { const text = r.text.toLowerCase();

if (text.includes("pizza")) keywords.push("Pizza"); if (text.includes("pasta")) keywords.push("Pasta"); if (text.includes("burger")) keywords.push("Burger"); if (text.includes("ramen")) keywords.push("Ramen"); if (text.includes("salad")) keywords.push("Salad"); 

});

const unique = [...new Set(keywords)].slice(0, 5);

return Response.json({ items: unique.length ? unique : ["Popular items not available"] }); }

// ================= PLACES API ================= // /app/api/places/route.js

export async function GET(req) { const { searchParams } = new URL(req.url); const lat = searchParams.get("lat"); const lng = searchParams.get("lng");

const apiKey = process.env.GOOGLE_API_KEY;

const res = await fetch( https://maps.googleapis.com/maps/api/place/nearbysearch/json?location=${lat},${lng}&radius=1000&type=restaurant&key=${apiKey} );

const data = await res.json();

return Response.json(data); }

