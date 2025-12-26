# Array Data Structures Portfolio

Comprehensive array-based data structure implementations in Java.

## 📁 Project Structure

### Array List
- **ArrayList.java** - Dynamic array implementation
- **ArrayOrderedList.java** - Ordered list using arrays
- **ArrayUnorderedList.java** - Unordered list using arrays

### Array Stack  
- **ArrayStack.java** - Stack implementation using dynamic array
- **StackADT.java** - Stack interface definition

### Array Queue
- **ArrayQueue.java** (CircularArrayQueue.java) - Circular array queue implementation
- **QueueADT.java** - Queue interface definition

## 🎯 Features
- All implementations use arrays (not linked nodes)
- Dynamic resizing with amortized O(1) operations
- Circular buffer implementation for efficient queue operations
- Comprehensive error handling and edge cases

## 📊 Performance Characteristics
| Operation | ArrayList | ArrayStack | ArrayQueue |
|-----------|-----------|------------|------------|
| Access    | O(1)      | O(1)       | O(1)       |
| Insert    | O(n)      | O(1)*      | O(1)*      |
| Remove    | O(n)      | O(1)       | O(1)       |
| Search    | O(n)      | O(n)       | O(n)       |

*amortized time complexity

## 🚀 Quick Start
\\\ash
git clone https://github.com/notchameleon/array-data-structures.git
cd array-data-structures
\\\

## 📝 License
MIT License - Educational/Portfolio Use
