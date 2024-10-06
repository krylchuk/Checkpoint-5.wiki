```

// npm install @paypal/react-paypal-js
import React, { useState } from "react";
import { PayPalScriptProvider, PayPalButtons } from "@paypal/react-paypal-js";
import axios from "axios";

const PayPalButtonComponent = ({ productPrice }) => {
  // Налаштування для PayPal
  const initialOptions = {
    clientId: "AT7bU2agmNJZxFFbeUMLeYUOYiaRsAeUvswHEA4b6WnxOvTxA4X95pAG2JFFNxPFuoCrBwFtnrPVdTIw", 
    currency: "EUR",
    intent: "capture"
  };

  // Стан для зберігання ціни продукту
  const [price, setPrice] = useState(productPrice);

  // Створення замовлення з динамічною ціною
  const createOrder = (data, actions) => {
    return actions.order.create({
      purchase_units: [
        {
          amount: {
            currency_code: "EUR",
            value: price // Динамічна сума замовлення на основі productPrice
          }
        }
      ]
    });
  };

  // Викликається після успішної оплати
  const onApprove = (data, actions) => {
    return actions.order.capture().then(function(details) {
      // Показуємо користувачу успішне повідомлення
      alert("Transaction completed by " + details.payer.name.given_name);

      // Дані про транзакцію для збереження на сервері
      const transactionData = {
        payer_name: details.payer.name.given_name,
        payer_email: details.payer.email_address,
        transaction_id: details.id,
        amount: details.purchase_units[0].amount.value
      };

      // Відправляємо дані на сервер за допомогою axios
      axios.post('http://localhost:5000/api/save-transaction', transactionData)
        .then(response => {
          console.log('Transaction saved:', response.data);
        })
        .catch(error => {
          console.error('Error saving transaction:', error);
        });
    });
  };

  return (
    <PayPalScriptProvider options={initialOptions}>
      <PayPalButtons 
        style={{ layout: "horizontal" }} // Горизонтальне розташування кнопок
        createOrder={(data, actions) => createOrder(data, actions)} 
        onApprove={(data, actions) => onApprove(data, actions)}
      />
    </PayPalScriptProvider>
  );
};

export default PayPalButtonComponent;



//
// Наприклад, використання компонента з динамічною ціною продукту
const MyProductPage = () => {
  const productPrice = 19.99; // Ціна обраного продукту, яку користувач вибрав

  return (
    <div>
      <h1>Checkout</h1>
      <PayPalButtonComponent productPrice={productPrice} />
    </div>
  );
};

```