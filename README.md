# bakeit-stock-management
Bakeit is a smart stock management app designed to help businesses track inventory, manage production, and control stock movement in real time.
import React, { useEffect, useMemo, useReducer, useRef, useState } from "react";
import { View, Text, TextInput, FlatList, TouchableOpacity, ScrollView, StyleSheet, Alert } from "react-native";
import AsyncStorage from "@react-native-async-storage/async-storage";
import { initializeApp } from "firebase/app";
import { getAuth, signInWithEmailAndPassword } from "firebase/auth";
import { getFirestore, collection, addDoc, getDocs, updateDoc, doc } from "firebase/firestore";

const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_AUTH_DOMAIN",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_STORAGE_BUCKET",
  messagingSenderId: "YOUR_SENDER_ID",
  appId: "YOUR_APP_ID",
};

const app = initializeApp(firebaseConfig);
const auth = getAuth(app);
const db = getFirestore(app);

const APP_NAME = "BakeIt Enterprise ERP";
const LOW_STOCK = 5;

const initialState = {
  user: null,
  role: null,
  warehouse: "MAIN",
  items: [],
  warehouses: ["MAIN", "STORE1", "STORE2"],
  productions: [],
  reports: [],
};

function reducer(state, action) {
  switch (action.type) {
    case "LOGIN":
      return { ...state, user: action.user, role: action.role };
    case "SET_WAREHOUSE":
      return { ...state, warehouse: action.payload };
    case "SET_DATA":
      return { ...state, ...action.payload };
    case "SET_ITEMS":
      return { ...state, items: action.payload };
    case "ADD_REPORT":
      return { ...state, reports: [...state.reports, action.payload] };
    case "ADD_PRODUCTION":
      return { ...state, productions: [...state.productions, action.payload] };
    default:
      return state;
  }
}

export default function App() {
  const [state, dispatch] = useReducer(reducer, initialState);

  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");

  const [itemName, setItemName] = useState("");
  const [qty, setQty] = useState("");
  const [adjustQty, setAdjustQty] = useState("");

  const [jobCard, setJobCard] = useState("");
  const [plan, setPlan] = useState("");
  const [prodQty, setProdQty] = useState("");

  const alertedRef = useRef(new Set());

  const persistKey = APP_NAME;

  useEffect(() => {
    (async () => {
      try {
        const data = await AsyncStorage.getItem(persistKey);
        if (data) dispatch({ type: "SET_DATA", payload: JSON.parse(data) });
      } catch {}
    })();
  }, []);

  useEffect(() => {
    (async () => {
      try {
        await AsyncStorage.setItem(persistKey, JSON.stringify(state));
      } catch {}
    })();
  }, [state]);

  const login = async () => {
    if (!email || !password) return;
    try {
      const res = await signInWithEmailAndPassword(auth, email.trim(), password);
      const role = email.includes("admin") ? "admin" : email.includes("manager") ? "manager" : "staff";
      dispatch({ type: "LOGIN", user: res.user, role });
      await loadWarehouseData("MAIN");
    } catch (e) {
      Alert.alert("Login Failed", e.message || "Error");
    }
  };

  const switchWarehouse = async (wh) => {
    dispatch({ type: "SET_WAREHOUSE", payload: wh });
    await loadWarehouseData(wh);
  };

  const loadWarehouseData = async (warehouse) => {
    try {
      const snap = await getDocs(collection(db, `warehouses/${warehouse}/stock`));
      const data = snap.docs.map(d => ({ id: d.id, ...d.data() }));
      dispatch({ type: "SET_ITEMS", payload: data });
    } catch (e) {
      Alert.alert("Load Error", e.message || "Error");
    }
  };

  const addStock = async () => {
    const q = parseInt(qty, 10);
    if (!itemName || !Number.isFinite(q) || q <= 0) return;
    try {
      await addDoc(collection(db, `warehouses/${state.warehouse}/stock`), {
        name: itemName.trim(),
        quantity: q,
        warehouse: state.warehouse,
        createdBy: state.user?.email || "system",
        timestamp: new Date().toISOString(),
      });
      setItemName("");
      setQty("");
      await loadWarehouseData(state.warehouse);
      await generateReport("STOCK_ADD", itemName, q);
    } catch (e) {
      Alert.alert("Add Error", e.message || "Error");
    }
  };

  const updateStock = async (id, newQty) => {
    if (!Number.isFinite(newQty) || newQty < 0) {
      Alert.alert("Error", "Invalid quantity");
      return;
    }
    try {
      await updateDoc(doc(db, `warehouses/${state.warehouse}/stock`, id), { quantity: newQty });
      await loadWarehouseData(state.warehouse);
    } catch (e) {
      Alert.alert("Update Error", e.message || "Error");
    }
  };

  const receive = async (item) => {
    const q = parseInt(adjustQty, 10);
    if (!Number.isFinite(q) || q <= 0) return;
    await updateStock(item.id, (item.quantity || 0) + q);
    setAdjustQty("");
    await generateReport("RECEIVE", item.name, q);
  };

  const dispatchStock = async (item) => {
    const q = parseInt(adjustQty, 10);
    if (!Number.isFinite(q) || q <= 0) return;
    if ((item.quantity || 0) < q) {
      Alert.alert("Error", "Insufficient stock");
      return;
    }
    await updateStock(item.id, (item.quantity || 0) - q);
    setAdjustQty("");
    await generateReport("DISPATCH", item.name, q);
  };

  const recordProduction = async () => {
    const q = parseInt(prodQty, 10);
    if (!jobCard || !plan || !Number.isFinite(q) || q <= 0) return;
    try {
      await addDoc(collection(db, `warehouses/${state.warehouse}/production`), {
        jobCard: jobCard.trim(),
        plan: plan.trim(),
        quantity: q,
        warehouse: state.warehouse,
        user: state.user?.email || "system",
        date: new Date().toISOString(),
      });
      dispatch({ type: "ADD_PRODUCTION", payload: { jobCard, plan, quantity: q, date: new Date().toISOString() } });
      setJobCard("");
      setPlan("");
      setProdQty("");
      await generateReport("PRODUCTION", jobCard, q);
    } catch (e) {
      Alert.alert("Production Error", e.message || "Error");
    }
  };

  const generateReport = async (type, item, q) => {
    const report = {
      type,
      item,
      qty: q,
      warehouse: state.warehouse,
      user: state.user?.email,
      date: new Date().toISOString(),
    };
    try {
      await addDoc(collection(db, "reports"), report);
      dispatch({ type: "ADD_REPORT", payload: report });
    } catch {}
  };

  useEffect(() => {
    state.items.forEach((i) => {
      if ((i.quantity || 0) <= LOW_STOCK && !alertedRef.current.has(i.id)) {
        alertedRef.current.add(i.id);
        Alert.alert("Low Stock", `${i.name} is low (${i.quantity})`);
      }
      if ((i.quantity || 0) > LOW_STOCK && alertedRef.current.has(i.id)) {
        alertedRef.current.delete(i.id);
      }
    });
  }, [state.items]);

  const totalStock = useMemo(() => state.items.reduce((a, b) => a + (b.quantity || 0), 0), [state.items]);

  if (!state.user) {
    return (
      <View style={styles.container}>
        <Text style={styles.title}>🏭 {APP_NAME}</Text>
        <TextInput placeholder="Email" style={styles.input} value={email} onChangeText={setEmail} />
        <TextInput placeholder="Password" secureTextEntry style={styles.input} value={password} onChangeText={setPassword} />
        <TouchableOpacity style={styles.btn} onPress={login}>
          <Text style={styles.btnText}>Login</Text>
        </TouchableOpacity>
      </View>
    );
  }

  return (
    <ScrollView style={styles.container}>
      <Text style={styles.title}>{APP_NAME}</Text>
      <Text>Role: {state.role}</Text>
      <Text>Warehouse: {state.warehouse}</Text>

      <View style={{ flexDirection: "row", marginVertical: 10 }}>
        {state.warehouses.map(w => (
          <TouchableOpacity key={w} onPress={() => switchWarehouse(w)}>
            <Text style={{ marginRight: 10, fontWeight: "bold" }}>{w}</Text>
          </TouchableOpacity>
        ))}
      </View>

      <TextInput placeholder="Item" style={styles.input} value={itemName} onChangeText={setItemName} />
      <TextInput placeholder="Qty" style={styles.input} value={qty} onChangeText={setQty} keyboardType="numeric" />
      <TouchableOpacity style={styles.btn} onPress={addStock}>
        <Text style={styles.btnText}>Add Stock</Text>
      </TouchableOpacity>

      <TextInput placeholder="Adjust Qty" style={styles.input} value={adjustQty} onChangeText={setAdjustQty} keyboardType="numeric" />

      {state.items.map(i => (
        <View key={i.id} style={styles.card}>
          <View style={{ flexDirection: "row", justifyContent: "space-between" }}>
            <Text>{i.name}</Text>
            <Text style={{ color: (i.quantity || 0) <= LOW_STOCK ? "red" : "green" }}>{i.quantity}</Text>
          </View>
          <View style={{ flexDirection: "row", marginTop: 8 }}>
            <TouchableOpacity onPress={() => receive(i)} style={{ marginRight: 12 }}>
              <Text style={{ color: "green" }}>IN</Text>
            </TouchableOpacity>
            <TouchableOpacity onPress={() => dispatchStock(i)}>
              <Text style={{ color: "red" }}>OUT</Text>
            </TouchableOpacity>
          </View>
        </View>
      ))}

      <Text style={{ marginTop: 20, fontSize: 18 }}>Production</Text>
      <TextInput placeholder="Job Card" style={styles.input} value={jobCard} onChangeText={setJobCard} />
      <TextInput placeholder="Plan" style={styles.input} value={plan} onChangeText={setPlan} />
      <TextInput placeholder="Qty" style={styles.input} value={prodQty} onChangeText={setProdQty} keyboardType="numeric" />
      <TouchableOpacity style={styles.btn} onPress={recordProduction}>
        <Text style={styles.btnText}>Record Production</Text>
      </TouchableOpacity>

      <Text style={{ marginTop: 20, fontSize: 18 }}>Reports</Text>
      {state.reports.slice(-5).map((r, index) => (
        <View key={index} style={styles.report}>
          <Text>{r.type}</Text>
          <Text>{r.item} - {r.qty}</Text>
          <Text>{r.warehouse}</Text>
        </View>
      ))}
    </ScrollView>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, padding: 20, marginTop: 40, backgroundColor: "#f5f5f5" },
  title: { fontSize: 22, fontWeight: "bold", marginBottom: 10 },
  input: { backgroundColor: "#fff", padding: 10, marginTop: 10, borderRadius: 8 },
  btn: { backgroundColor: "black", padding: 12, marginTop: 10, borderRadius: 8 },
  btnText: { color: "white", textAlign: "center" },
  card: { backgroundColor: "white", padding: 10, marginTop: 8, borderRadius: 8 },
  report: { backgroundColor: "#fff", padding: 10, marginTop: 8, borderRadius: 8, borderLeftWidth: 4, borderLeftColor: "blue" }
});
