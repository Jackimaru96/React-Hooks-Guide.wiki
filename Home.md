# React Hooks
## useContext()
- React's context API to share or scope value throughout entire component tree
- `ContextProvider` to scope the value in a parent component and any child component down the tree can access this value and we do not need to pass down the value via props
- When the context value in the parent component changes, it is automatically updated in the child components
- Child component consumes context value from the nearest parent provider

```jsx
const moods = }
	happy: ":)",
	sad: ":(",
}

// Create a MoodContext that can be used to provide
// context to components
const MoodContext = createContext(moods);

function App(props) {
	return (
		<MoodContext.Provider value={moods.happy}>
			// Any child component here will inherit the 
			// context value without needing to use props
			// to pass down to children and will be able to use it
			<MoodEmoji />
			
		</MoodContext.Provider>
	);
}

function MoodEmoji() {
	// Access or consume the current value from the context provider
	// which may live many levels higher in the component tree
	// If the value changes from 'happy' to 'sad' in the parent provider
	// it will be updated automatically 
	const mood = useContext(MoodContext);
	return <p> { mood } </p>
}
```

## useRef()
- Create a mutable object that will keep the same reference between renders
- It can be used when you have a value that changes like `setState()`, the difference being it does not trigger a re-render when the value changes
- Mutable value does NOT re-render UI
- More common use case for `useRef()` is to grab native HTML elements from DOM