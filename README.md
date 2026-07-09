<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>apex3d - 3D Printing Store</title>
    
    <script src="https://unpkg.com/react@18/umd/react.development.js" crossorigin></script>
    <script src="https://unpkg.com/react-dom@18/umd/react-dom.development.js" crossorigin></script>
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
    <script src="https://cdn.tailwindcss.com"></script>
    
    <style>
        body { font-family: system-ui, -apple-system, sans-serif; background-color: #f8fafc; color: #0f172a; margin: 0; }
        .pb-safe { padding-bottom: env(safe-area-inset-bottom, 4rem); }
        .line-clamp-2 { display: -webkit-box; -webkit-line-clamp: 2; -webkit-box-orient: vertical; overflow: hidden; }
    </style>
</head>
<body>

    <div id="root"></div>

    <script type="text/babel">
        const { useState, useEffect, createContext, useContext } = React;

        // ==========================================
        // 1. ICONS (Replaced Lucide React with SVG)
        // ==========================================
        const Icons = {
            Home: (props) => <svg className={props.className} xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor" strokeWidth="2"><path d="m3 9 9-7 9 7v11a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z"></path><polyline points="9 22 9 12 15 12 15 22"></polyline></svg>,
            ShoppingCart: (props) => <svg className={props.className} xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor" strokeWidth="2"><circle cx="8" cy="21" r="1"/><circle cx="19" cy="21" r="1"/><path d="M2.05 2.05h2l2.66 12.42a2 2 0 0 0 2 1.58h9.78a2 2 0 0 0 1.95-1.57l1.65-7.43H5.12"/></svg>,
            User: (props) => <svg className={props.className} xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor" strokeWidth="2"><path d="M19 21v-2a4 4 0 0 0-4-4H9a4 4 0 0 0-4 4v2"/><circle cx="12" cy="7" r="4"/></svg>,
            PackagePlus: (props) => <svg className={props.className} xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor" strokeWidth="2"><path d="M16 16h6"/><path d="M19 13v6"/><path d="M21 10V8a2 2 0 0 0-1-1.73l-7-4a2 2 0 0 0-2 0l-7 4A2 2 0 0 0 3 8v8a2 2 0 0 0 1 1.73l7 4a2 2 0 0 0 2 0l2-1.14"/><path d="m7.5 4.27 9 5.15"/><polyline points="3.29 7 12 12 20.71 7"/><line x1="12" x2="12" y1="22" y2="12"/></svg>,
            PenTool: (props) => <svg className={props.className} xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor" strokeWidth="2"><path d="m12 19 7-7 3 3-7 7-3-3z"/><path d="m18 13-1.5-7.5L2 2l3.5 14.5L13 18l5-5z"/><path d="m2 2 7.586 7.586"/><circle cx="11" cy="11" r="2"/></svg>,
            LayoutDashboard: (props) => <svg className={props.className} xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor" strokeWidth="2"><rect width="7" height="9" x="3" y="3" rx="1"/><rect width="7" height="5" x="14" y="3" rx="1"/><rect width="7" height="9" x="14" y="12" rx="1"/><rect width="7" height="5" x="3" y="16" rx="1"/></svg>,
            Trash2: (props) => <svg className={props.className} xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor" strokeWidth="2"><path d="M3 6h18"/><path d="M19 6v14c0 1-1 2-2 2H7c-1 0-2-1-2-2V6"/><path d="M8 6V4c0-1 1-2 2-2h4c1 0 2 1 2 2v2"/><line x1="10" x2="10" y1="11" y2="17"/><line x1="14" x2="14" y1="11" y2="17"/></svg>,
            Edit: (props) => <svg className={props.className} xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor" strokeWidth="2"><path d="M12 20h9"/><path d="M16.5 3.5a2.12 2.12 0 0 1 3 3L7 19l-4 1 1-4Z"/></svg>,
            Plus: (props) => <svg className={props.className} xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor" strokeWidth="2"><path d="M5 12h14"/><path d="M12 5v14"/></svg>,
            Minus: (props) => <svg className={props.className} xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor" strokeWidth="2"><path d="M5 12h14"/></svg>,
            Upload: (props) => <svg className={props.className} xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor" strokeWidth="2"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="17 8 12 3 7 8"/><line x1="12" x2="12" y1="3" y2="15"/></svg>,
            CheckCircle: (props) => <svg className={props.className} xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor" strokeWidth="2"><path d="M22 11.08V12a10 10 0 1 1-5.93-9.14"/><path d="m9 11 3 3L22 4"/></svg>,
            CreditCard: (props) => <svg className={props.className} xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor" strokeWidth="2"><rect width="20" height="14" x="2" y="5" rx="2"/><line x1="2" x2="22" y1="10" y2="10"/></svg>,
            ArrowLeft: (props) => <svg className={props.className} xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor" strokeWidth="2"><path d="m12 19-7-7 7-7"/><path d="M19 12H5"/></svg>,
            LogOut: (props) => <svg className={props.className} xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor" strokeWidth="2"><path d="M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4"/><polyline points="16 17 21 12 16 7"/><line x1="21" x2="9" y1="12" y2="12"/></svg>
        };

        // ==========================================
        // 2. STATE MANAGEMENT (Mocking Firebase & Zustand)
        // ==========================================
        const AppContext = createContext(undefined);

        const INITIAL_PRODUCTS = [
            { id: "p1", name: "Articulated Dragon", description: "Fully flexible 3D printed dragon toy.", price: 15.99, imageUrl: "https://images.unsplash.com/photo-1615526618585-613d2f243026?auto=format&fit=crop&q=80&w=400", category: "Toys" },
            { id: "p2", name: "Mechanical Keyboard Case", description: "Custom 60% keyboard case.", price: 35.00, imageUrl: "https://images.unsplash.com/photo-1595225476474-87563907a212?auto=format&fit=crop&q=80&w=400", category: "Electronics" }
        ];

        function AppProvider({ children }) {
            const [user, setUser] = useState(null);
            const [registeredUsers, setRegisteredUsers] = useState([]);
            const [products, setProducts] = useState(INITIAL_PRODUCTS);
            const [cart, setCart] = useState([]);
            const [orders, setOrders] = useState([]);
            const [customRequests, setCustomRequests] = useState([]);

            const addToCart = (product) => {
                setCart(prev => {
                    const existing = prev.find(item => item.id === product.id);
                    if (existing) return prev.map(item => item.id === existing.id ? { ...item, quantity: item.quantity + 1 } : item);
                    return [...prev, { ...product, quantity: 1 }];
                });
            };
            const removeFromCart = (id) => setCart(prev => prev.filter(item => item.id !== id));
            const updateQuantity = (id, quantity) => setCart(prev => prev.map(item => item.id === id ? { ...item, quantity } : item));
            const clearCart = () => setCart([]);

            return (
                <AppContext.Provider value={{ 
                    user, setUser, registeredUsers, setRegisteredUsers,
                    products, setProducts, cart, addToCart, removeFromCart, updateQuantity, clearCart,
                    orders, setOrders, customRequests, setCustomRequests
                }}>
                    {children}
                </AppContext.Provider>
            );
        }

        const useStore = () => useContext(AppContext);

        // ==========================================
        // 3. COMPONENTS
        // ==========================================

        function HomePage({ setCurrentTab }) {
            const { products, addToCart } = useStore();
            return (
                <div className="max-w-7xl mx-auto px-4 py-6 pb-24">
                    <div className="flex justify-between items-center mb-8">
                        <div>
                            <h1 className="text-3xl font-bold text-slate-900 tracking-tight">3D Printed Products</h1>
                            <p className="text-slate-500 mt-1">Discover unique creations</p>
                        </div>
                    </div>
                    <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6">
                        {products.map(product => (
                            <div key={product.id} className="bg-white rounded-xl shadow-sm border border-slate-200 overflow-hidden group flex flex-col">
                                <div className="aspect-square bg-slate-100 overflow-hidden relative">
                                    <img src={product.imageUrl} alt={product.name} className="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300" />
                                </div>
                                <div className="p-5 flex-1 flex flex-col">
                                    <span className="text-xs font-semibold text-blue-600 uppercase tracking-wider mb-2">{product.category}</span>
                                    <h3 className="font-bold text-lg text-slate-900 mb-1">{product.name}</h3>
                                    <p className="text-slate-500 text-sm mb-4 line-clamp-2">{product.description}</p>
                                    <div className="mt-auto flex items-center justify-between">
                                        <span className="text-xl font-bold text-slate-900">${parseFloat(product.price).toFixed(2)}</span>
                                        <button onClick={() => addToCart(product)} className="bg-slate-900 text-white p-2.5 rounded-lg hover:bg-slate-800 transition-colors flex items-center gap-2">
                                            <Icons.ShoppingCart className="w-5 h-5" />
                                            <span className="sr-only">Add to Cart</span>
                                        </button>
                                    </div>
                                </div>
                            </div>
                        ))}
                    </div>
                </div>
            );
        }

        function CartPage({ setCurrentTab }) {
            const { cart, removeFromCart, updateQuantity, clearCart, user, setOrders } = useStore();
            const [isCheckingOut, setIsCheckingOut] = useState(false);
            const [success, setSuccess] = useState(false);
            const total = cart.reduce((sum, item) => sum + item.price * item.quantity, 0);

            const handleCheckout = () => {
                if (!user) { setCurrentTab('auth'); return; }
                if (cart.length === 0) return;
                setIsCheckingOut(true);
                setTimeout(() => {
                    setOrders(prev => [{ id: 'ORD-' + Date.now(), userId: user.email, items: [...cart], total, date: new Date().toLocaleDateString() }, ...prev]);
                    clearCart();
                    setSuccess(true);
                    setTimeout(() => setCurrentTab('profile'), 2000);
                }, 1500);
            };

            if (success) return (
                <div className="max-w-md mx-auto mt-20 p-8 bg-white rounded-xl shadow-sm border border-green-200 text-center">
                    <div className="w-16 h-16 bg-green-100 text-green-600 rounded-full flex items-center justify-center mx-auto mb-4"><Icons.CreditCard className="w-8 h-8" /></div>
                    <h2 className="text-2xl font-bold text-slate-900 mb-2">Payment Successful!</h2>
                    <p className="text-slate-600">Your order has been placed. Redirecting to your profile...</p>
                </div>
            );

            return (
                <div className="max-w-4xl mx-auto px-4 py-6 pb-24">
                    <h1 className="text-3xl font-bold text-slate-900 mb-8 tracking-tight">Your Cart</h1>
                    {cart.length === 0 ? (
                        <div className="text-center py-20 bg-white rounded-xl border border-slate-200">
                            <Icons.ShoppingCart className="w-16 h-16 text-slate-300 mx-auto mb-4" />
                            <p className="text-slate-500 text-lg">Your cart is empty.</p>
                        </div>
                    ) : (
                        <div className="grid grid-cols-1 lg:grid-cols-3 gap-8">
                            <div className="lg:col-span-2 space-y-4">
                                {cart.map(item => (
                                    <div key={item.id} className="flex flex-col sm:flex-row items-center gap-4 bg-white p-4 rounded-xl border border-slate-200 shadow-sm">
                                        <img src={item.imageUrl} className="w-24 h-24 bg-slate-100 rounded-lg object-cover flex-shrink-0" />
                                        <div className="flex-1 text-center sm:text-left">
                                            <h3 className="font-semibold text-lg text-slate-900">{item.name}</h3>
                                            <p className="font-bold text-blue-600">${item.price.toFixed(2)}</p>
                                        </div>
                                        <div className="flex items-center gap-4">
                                            <div className="flex items-center gap-2 bg-slate-50 border border-slate-200 rounded-lg p-1">
                                                <button onClick={() => updateQuantity(item.id, Math.max(1, item.quantity - 1))} className="p-1"><Icons.Minus className="w-4 h-4" /></button>
                                                <span className="w-8 text-center font-medium">{item.quantity}</span>
                                                <button onClick={() => updateQuantity(item.id, item.quantity + 1)} className="p-1"><Icons.Plus className="w-4 h-4" /></button>
                                            </div>
                                            <button onClick={() => removeFromCart(item.id)} className="p-2 text-red-500 hover:bg-red-50 rounded-lg"><Icons.Trash2 className="w-5 h-5" /></button>
                                        </div>
                                    </div>
                                ))}
                            </div>
                            <div className="lg:col-span-1">
                                <div className="bg-white p-6 rounded-xl border border-slate-200 shadow-sm">
                                    <h2 className="text-xl font-bold text-slate-900 mb-6">Order Summary</h2>
                                    <div className="space-y-4 mb-6 text-slate-600">
                                        <div className="flex justify-between"><span>Subtotal</span><span>${total.toFixed(2)}</span></div>
                                        <div className="flex justify-between"><span>Shipping</span><span>Free</span></div>
                                        <div className="border-t border-slate-200 pt-4 flex justify-between font-bold text-lg text-slate-900">
                                            <span>Total</span><span>${total.toFixed(2)}</span>
                                        </div>
                                    </div>
                                    <button onClick={handleCheckout} disabled={isCheckingOut} className="w-full py-3 bg-slate-900 text-white rounded-lg hover:bg-slate-800 font-medium flex items-center justify-center gap-2">
                                        <Icons.CreditCard className="w-5 h-5" /> {isCheckingOut ? 'Processing...' : 'Checkout'}
                                    </button>
                                </div>
                            </div>
                        </div>
                    )}
                </div>
            );
        }

        function CustomRequestPage({ setCurrentTab }) {
            const { user, setCustomRequests } = useStore();
            const [photoUrl, setPhotoUrl] = useState('');
            const [instructions, setInstructions] = useState('');
            const [expectedDays, setExpectedDays] = useState('');
            const [mobile, setMobile] = useState('');
            const [success, setSuccess] = useState(false);

            if (!user) { setCurrentTab('auth'); return null; }

            const handlePhotoUpload = (e) => {
                const file = e.target.files[0];
                if (file) {
                    const reader = new FileReader();
                    reader.onloadend = () => setPhotoUrl(reader.result);
                    reader.readAsDataURL(file);
                }
            };

            const handleSubmit = (e) => {
                e.preventDefault();
                setCustomRequests(prev => [{ id: 'CR-' + Date.now(), userId: user.email, photoUrl, instructions, expectedDays, mobile }, ...prev]);
                setSuccess(true);
            };

            if (success) return (
                <div className="max-w-md mx-auto mt-20 p-8 bg-white rounded-xl shadow-sm border border-green-200 text-center">
                    <Icons.CheckCircle className="w-16 h-16 text-green-500 mx-auto mb-4" />
                    <h2 className="text-2xl font-bold text-slate-900 mb-2">Request Submitted!</h2>
                    <p className="text-slate-600 mb-6">We will review your custom 3D print request and contact you shortly.</p>
                    <button onClick={() => setCurrentTab('home')} className="px-6 py-2 bg-blue-600 text-white rounded-lg font-medium">Return Home</button>
                </div>
            );

            return (
                <div className="max-w-2xl mx-auto px-4 py-6 pb-24">
                    <div className="mb-8">
                        <h1 className="text-3xl font-bold text-slate-900 tracking-tight">Custom 3D Print Request</h1>
                        <p className="text-slate-500 mt-2">Have a specific design in mind? Upload it here.</p>
                    </div>
                    <form onSubmit={handleSubmit} className="bg-white p-6 sm:p-8 rounded-xl shadow-sm border border-slate-200 space-y-6">
                        <div>
                            <label className="block text-sm font-medium text-slate-700 mb-2">Upload Reference Image</label>
                            <div className="border-2 border-dashed border-slate-300 rounded-lg p-6 flex flex-col items-center justify-center bg-slate-50 relative">
                                {photoUrl ? <img src={photoUrl} className="h-48 object-contain rounded" /> : <><Icons.Upload className="w-10 h-10 text-slate-400 mb-2" /><span className="text-sm text-slate-500">Click to upload</span></>}
                                <input type="file" accept="image/*" onChange={handlePhotoUpload} className="absolute inset-0 w-full h-full opacity-0 cursor-pointer" required={!photoUrl} />
                            </div>
                        </div>
                        <div>
                            <label className="block text-sm font-medium text-slate-700 mb-1">Instructions</label>
                            <textarea required rows="4" className="w-full px-4 py-2 border border-slate-300 rounded-lg outline-none" value={instructions} onChange={e => setInstructions(e.target.value)}></textarea>
                        </div>
                        <div className="grid grid-cols-1 sm:grid-cols-2 gap-6">
                            <div><label className="block text-sm font-medium text-slate-700 mb-1">Expected Days</label><input type="number" required className="w-full px-4 py-2 border rounded-lg outline-none" value={expectedDays} onChange={e => setExpectedDays(e.target.value)} /></div>
                            <div><label className="block text-sm font-medium text-slate-700 mb-1">Mobile Number</label><input type="tel" required className="w-full px-4 py-2 border rounded-lg outline-none" value={mobile} onChange={e => setMobile(e.target.value)} /></div>
                        </div>
                        <button type="submit" className="w-full bg-blue-600 text-white font-bold py-3 px-4 rounded-lg hover:bg-blue-700">Submit Request</button>
                    </form>
                </div>
            );
        }

        function ProfilePage({ setCurrentTab }) {
            const { user, setUser, orders } = useStore();
            if (!user) { setCurrentTab('auth'); return null; }
            const myOrders = orders.filter(o => o.userId === user.email);

            return (
                <div className="max-w-4xl mx-auto px-4 py-6 pb-24">
                    <div className="flex justify-between items-center mb-8 pb-4 border-b">
                        <h1 className="text-3xl font-bold text-slate-900">My Profile</h1>
                        <button onClick={() => { setUser(null); setCurrentTab('home'); }} className="flex items-center gap-2 text-red-600 font-medium">
                            <Icons.LogOut className="w-5 h-5" /> Logout
                        </button>
                    </div>
                    <div className="bg-white p-6 rounded-xl shadow-sm border border-slate-200 mb-8">
                        <h2 className="font-bold text-lg mb-4">Account Details</h2>
                        <p><strong>Name:</strong> {user.name}</p>
                        <p><strong>Email:</strong> {user.email}</p>
                        <p><strong>Mobile:</strong> {user.mobile}</p>
                        <p><strong>Address:</strong> {user.address}</p>
                    </div>
                    <h2 className="font-bold text-xl mb-4">Order History</h2>
                    {myOrders.length === 0 ? <p className="text-slate-500">No orders found.</p> : (
                        <div className="space-y-4">
                            {myOrders.map(o => (
                                <div key={o.id} className="bg-white p-4 rounded-xl border border-slate-200 shadow-sm">
                                    <div className="flex justify-between font-bold border-b pb-2 mb-2"><span>{o.id}</span><span>{o.date}</span></div>
                                    {o.items.map(i => <div key={i.id} className="flex justify-between text-sm py-1"><span>{i.quantity}x {i.name}</span><span>${(i.price * i.quantity).toFixed(2)}</span></div>)}
                                    <div className="flex justify-between font-bold mt-3 pt-2 border-t"><span>Total</span><span>${o.total.toFixed(2)}</span></div>
                                </div>
                            ))}
                        </div>
                    )}
                </div>
            );
        }

        function AdminPage({ setCurrentTab }) {
            const { user, products, setProducts } = useStore();
            const [view, setView] = useState('list');
            const [formData, setFormData] = useState({ id:'', name: '', description: '', price: '', imageUrl: '', category: '' });

            if (user?.email !== 'sachin2317u@gmail.com') { setCurrentTab('home'); return null; }

            const handleDelete = (id) => setProducts(products.filter(p => p.id !== id));
            
            const handleSave = (e) => {
                e.preventDefault();
                const payload = { ...formData, price: parseFloat(formData.price) };
                if (formData.id) setProducts(products.map(p => p.id === formData.id ? payload : p));
                else setProducts([{ ...payload, id: 'p' + Date.now() }, ...products]);
                setView('list');
            };

            const handleImageUpload = (e) => {
                const file = e.target.files[0];
                if (file) {
                    const reader = new FileReader();
                    reader.onloadend = () => setFormData({...formData, imageUrl: reader.result});
                    reader.readAsDataURL(file);
                }
            };

            return (
                <div className="max-w-5xl mx-auto px-4 py-6 pb-24">
                    <div className="flex items-center justify-between mb-8 pb-4 border-b border-slate-200">
                        <div className="flex items-center gap-3">
                            <div className="w-12 h-12 bg-slate-900 text-white rounded-lg flex items-center justify-center"><Icons.PackagePlus className="w-6 h-6" /></div>
                            <div><h1 className="text-2xl font-bold text-slate-900">Admin Dashboard</h1></div>
                        </div>
                        {view === 'list' ? (
                            <button onClick={() => { setFormData({ id:'', name: '', description: '', price: '', imageUrl: '', category: '' }); setView('add'); }} className="flex items-center gap-2 bg-blue-600 text-white px-4 py-2 rounded-lg font-medium"><Icons.Plus className="w-5 h-5" /> Add Product</button>
                        ) : (
                            <button onClick={() => setView('list')} className="flex items-center gap-2 text-slate-600 font-medium"><Icons.ArrowLeft className="w-5 h-5" /> Back</button>
                        )}
                    </div>

                    {view === 'list' && (
                        <div className="bg-white rounded-xl shadow-sm border border-slate-200 overflow-hidden">
                            <table className="w-full text-left text-sm text-slate-600">
                                <thead className="bg-slate-50 border-b text-slate-700">
                                    <tr><th className="px-6 py-4">Product</th><th className="px-6 py-4">Price</th><th className="px-6 py-4 text-right">Actions</th></tr>
                                </thead>
                                <tbody className="divide-y divide-slate-200">
                                    {products.map(p => (
                                        <tr key={p.id} className="hover:bg-slate-50">
                                            <td className="px-6 py-4 flex gap-4 items-center">
                                                <img src={p.imageUrl} className="w-12 h-12 rounded object-cover border" />
                                                <div><p className="font-medium text-slate-900">{p.name}</p><p className="text-xs line-clamp-1">{p.category}</p></div>
                                            </td>
                                            <td className="px-6 py-4 font-medium">${p.price.toFixed(2)}</td>
                                            <td className="px-6 py-4 text-right">
                                                <button onClick={() => { setFormData(p); setView('edit'); }} className="p-2 text-slate-400 hover:text-blue-600"><Icons.Edit className="w-5 h-5" /></button>
                                                <button onClick={() => handleDelete(p.id)} className="p-2 text-slate-400 hover:text-red-600"><Icons.Trash2 className="w-5 h-5" /></button>
                                            </td>
                                        </tr>
                                    ))}
                                </tbody>
                            </table>
                        </div>
                    )}

                    {(view === 'add' || view === 'edit') && (
                        <form onSubmit={handleSave} className="bg-white p-6 rounded-xl border border-slate-200 space-y-4">
                            <input type="text" placeholder="Product Name" required className="w-full p-2 border rounded" value={formData.name} onChange={e => setFormData({...formData, name: e.target.value})} />
                            <input type="number" step="0.01" placeholder="Price" required className="w-full p-2 border rounded" value={formData.price} onChange={e => setFormData({...formData, price: e.target.value})} />
                            <input type="text" placeholder="Category" required className="w-full p-2 border rounded" value={formData.category} onChange={e => setFormData({...formData, category: e.target.value})} />
                            <textarea placeholder="Description" required className="w-full p-2 border rounded" value={formData.description} onChange={e => setFormData({...formData, description: e.target.value})} />
                            <div>
                                <label className="block text-sm font-medium mb-2">Upload Image</label>
                                <input type="file" accept="image/*" onChange={handleImageUpload} className="w-full border p-2" />
                                {formData.imageUrl && <img src={formData.imageUrl} className="h-20 mt-2 rounded" />}
                            </div>
                            <button type="submit" className="w-full bg-slate-900 text-white p-3 rounded font-bold">Save Product</button>
                        </form>
                    )}
                </div>
            );
        }

        function AuthPage({ setCurrentTab }) {
            const { setUser, registeredUsers, setRegisteredUsers } = useStore();
            const [isLogin, setIsLogin] = useState(true);
            const [formData, setFormData] = useState({ name: '', email: '', password: '', mobile: '', address: '' });
            const [error, setError] = useState('');

            const handleSubmit = (e) => {
                e.preventDefault();
                setError('');
                if (isLogin) {
                    const existingUser = registeredUsers.find(u => u.email === formData.email);
                    if (existingUser && existingUser.password === formData.password) {
                        setUser(existingUser); setCurrentTab('home');
                    } else if (formData.email === 'sachin2317u@gmail.com') {
                        // Admin Default bypass
                        const adminUser = { name: 'Admin', email: 'sachin2317u@gmail.com', password: formData.password };
                        setUser(adminUser); setRegisteredUsers([...registeredUsers, adminUser]); setCurrentTab('home');
                    } else {
                        setError('Invalid credentials or not registered.');
                    }
                } else {
                    if (registeredUsers.find(u => u.email === formData.email)) setError('Email already registered.');
                    else {
                        const newUser = { ...formData };
                        setRegisteredUsers([...registeredUsers, newUser]); setUser(newUser); setCurrentTab('home');
                    }
                }
            };

            return (
                <div className="max-w-md mx-auto mt-10 bg-white p-8 rounded-xl shadow-sm border border-slate-200">
                    <h2 className="text-2xl font-bold text-center text-slate-900 mb-6">{isLogin ? 'Sign In to apex3d' : 'Create an Account'}</h2>
                    {error && <div className="mb-4 p-3 bg-red-50 text-red-600 rounded-lg text-sm">{error}</div>}
                    <form onSubmit={handleSubmit} className="space-y-4">
                        {!isLogin && <><input type="text" placeholder="Full Name" required className="w-full p-2 border rounded" value={formData.name} onChange={e => setFormData({...formData, name: e.target.value})} /><input type="tel" placeholder="Mobile" required className="w-full p-2 border rounded" value={formData.mobile} onChange={e => setFormData({...formData, mobile: e.target.value})} /><textarea placeholder="Address" required className="w-full p-2 border rounded" value={formData.address} onChange={e => setFormData({...formData, address: e.target.value})} /></>}
                        <input type="email" placeholder="Email" required className="w-full p-2 border rounded" value={formData.email} onChange={e => setFormData({...formData, email: e.target.value})} />
                        <input type="password" placeholder="Password" required className="w-full p-2 border rounded" value={formData.password} onChange={e => setFormData({...formData, password: e.target.value})} />
                        <button type="submit" className="w-full bg-blue-600 text-white font-medium py-2 rounded-md">{isLogin ? 'Sign In' : 'Sign Up'}</button>
                    </form>
                    <div className="mt-6 text-center text-sm text-slate-600">
                        <button onClick={() => {setIsLogin(!isLogin); setError('')}} className="text-blue-600 font-medium">{isLogin ? 'Need an account? Sign Up' : 'Already have an account? Sign In'}</button>
                    </div>
                </div>
            );
        }

        // ==========================================
        // 4. MAIN APP COMPONENT
        // ==========================================
        function App() {
            const { user, cart } = useStore();
            const [currentTab, setCurrentTab] = useState('home');
            const cartItemsCount = cart.reduce((acc, item) => acc + item.quantity, 0);
            const isAdmin = user?.email === 'sachin2317u@gmail.com';

            const navItems = [
                { id: 'home', label: 'Products', icon: Icons.Home },
                { id: 'custom', label: 'Custom', icon: Icons.PenTool },
                { id: 'cart', label: 'Cart', icon: Icons.ShoppingCart, badge: cartItemsCount },
                { id: 'profile', label: 'Profile', icon: Icons.User },
                ...(isAdmin ? [{ id: 'admin', label: 'Admin', icon: Icons.LayoutDashboard }] : [])
            ];

            return (
                <div className="min-h-screen">
                    <header className="bg-white border-b border-slate-200 shadow-sm sticky top-0 z-40">
                        <div className="max-w-7xl mx-auto px-4 h-14 flex justify-center items-center">
                            <button onClick={() => setCurrentTab('home')} className="text-xl font-bold text-blue-600 flex items-center gap-2">
                                <Icons.PackagePlus className="w-6 h-6" /> apex3d
                            </button>
                        </div>
                    </header>
                    
                    <main>
                        {currentTab === 'home' && <HomePage setCurrentTab={setCurrentTab} />}
                        {currentTab === 'cart' && <CartPage setCurrentTab={setCurrentTab} />}
                        {currentTab === 'custom' && <CustomRequestPage setCurrentTab={setCurrentTab} />}
                        {currentTab === 'profile' && <ProfilePage setCurrentTab={setCurrentTab} />}
                        {currentTab === 'admin' && <AdminPage setCurrentTab={setCurrentTab} />}
                        {currentTab === 'auth' && <AuthPage setCurrentTab={setCurrentTab} />}
                    </main>

                    <nav className="fixed bottom-0 left-0 right-0 bg-white border-t border-slate-200 pb-safe z-50">
                        <div className="flex justify-around items-center h-16 max-w-md mx-auto">
                            {navItems.map(item => (
                                <button key={item.id} onClick={() => { if ((item.id === 'profile' || item.id === 'custom') && !user) setCurrentTab('auth'); else setCurrentTab(item.id); }} className={`flex flex-col items-center justify-center w-full h-full space-y-1 ${currentTab === item.id ? 'text-blue-600' : 'text-slate-500'}`}>
                                    <div className="relative">
                                        <item.icon className="w-6 h-6" />
                                        {item.badge > 0 && <span className="absolute -top-1 -right-2 bg-blue-600 text-white text-[10px] rounded-full w-4 h-4 flex items-center justify-center font-bold">{item.badge}</span>}
                                    </div>
                                    <span className="text-[10px] font-medium">{item.label}</span>
                                </button>
                            ))}
                        </div>
                    </nav>
                </div>
            );
        }

        const root = ReactDOM.createRoot(document.getElementById('root'));
        root.render(<AppProvider><App /></AppProvider>);
    </script>
</body>
</html>
