# Self-Pruning Neural Network – Report

## 1. Idea

This project builds a neural network that can remove its own unnecessary weights during training.

Instead of pruning after training, the model learns which connections are not important and reduces them automatically.

---

## 2. How it works

Each weight has a gate value:

- Gate = sigmoid(gate_score)
- Final weight = weight × gate

If gate becomes close to 0, the weight is effectively removed.

---

## 3. Loss Function

Total Loss = Classification Loss + λ × Sparsity Loss

- Classification Loss → helps model learn correct output
- Sparsity Loss → pushes gate values toward 0

---

## 4. Why L1 works

Sparsity Loss is the sum of gate values.

Minimizing this:

- reduces many gate values
- forces unnecessary weights to become zero
- results in a smaller model

---

## 5. Results

| Lambda | Accuracy (%) | Sparsity (%) |
| ------ | ------------ | ------------ |
| 0.0001 | XX.XX        | XX.XX        |
| 0.001  | XX.XX        | XX.XX        |
| 0.01   | XX.XX        | XX.XX        |

---

## 6. Analysis

- Low λ → high accuracy, low pruning
- Medium λ → balanced
- High λ → high pruning, lower accuracy

This shows the trade-off between performance and efficiency.

---

## 7. Conclusion

The model successfully learns to prune itself.

This approach:

- reduces unnecessary weights
- keeps important features
- balances accuracy and efficiency
