import React, { useState } from "react";
import {
  SafeAreaView,
  View,
  Text,
  TextInput,
  Button,
  StyleSheet
} from "react-native";

export default function App() {
  const [name, setName] = useState("");
  const [message, setMessage] = useState("");

  const handleSubmit = () => {
    setMessage(`Welcome, ${name}!`);
  };

  return (
    <SafeAreaView style={styles.container}>
      <Text style={styles.title}>
        Cross-Platform Web & Mobile App
      </Text>

      <TextInput
        style={styles.input}
        placeholder="Enter your name"
        value={name}
        onChangeText={setName}
      />

      <Button
        title="Submit"
        onPress={handleSubmit}
      />

      {message ? (
        <View style={styles.result}>
          <Text style={styles.resultText}>
            {message}
          </Text>
        </View>
      ) : null}
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: "center",
    padding: 20,
    backgroundColor: "#f5f5f5"
  },
  title: {
    fontSize: 24,
    fontWeight: "bold",
    marginBottom: 20,
    textAlign: "center"
  },
  input: {
    borderWidth: 1,
    borderColor: "#ccc",
    padding: 12,
    borderRadius: 8,
    marginBottom: 15,
    backgroundColor: "#fff"
  },
  result: {
    marginTop: 20,
    padding: 15,
    backgroundColor: "#007bff",
    borderRadius: 8
  },
  resultText: {
    color: "#fff",
    fontSize: 18,
    textAlign: "center"
  }
});
