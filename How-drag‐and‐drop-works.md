An explanation of how drag-and-drop works on the budgeting page.

## React DnD

- Draggable: https://docs.dndkit.com/api-documentation/draggable
- Droppable: https://docs.dndkit.com/api-documentation/droppable

### Everything happens within a context, `<DndContext>`

> Location: `src/app/budget/page.js`

Everything described here happens on the "budget" page, which is at `src/app/budget/page.js`. So, no it makes sense to define a context at this level, because this is the "highest" piece in a hierarchy, relative to the drag/drop behavior.

```js
import { DndContext } from '@dnd-kit/core';

const Budget = () => {
    return (
    <>
      <DndContext
        onDragEnd={(event) => {
          const { active, over } = event;
          console.log(`ACTIVE -> ${JSON.stringify(active)}`)
          console.log(`OVER -> ${JSON.stringify(over)}`)
        }}
      >

      </DndContext>
    </>
    );
};
```

### Put `useDroppable` on BudgeItem

We want to "drop" a transaction on a BudgetItem.

```js
const BudgetItem = ({ data }) => {
    const { name, planned, spent, transactions } = data;
    const { isOver, setNodeRef } = useDroppable({
        id: `droppable-${name}`
    });
    const style = {
        color: isOver ? 'green' : undefined
    }

    return (
      <div ref={setNodeRef} className={`border-t border-gray-100 ${isOver ? 'bg-lime-200' : ''}`}>
      {/* removed for brevity */}
      </div>
    );
};
```

### Put `useDraggable` on Transactions

We want to "drag" a transaction, to somewhere else.

```js
const TransactionsSideBarDisplay = () => {

  return (
    <div ref={setNodeRef} style={style}
      className={`${transform ? 'z-40' : ''} text-sm my-2 mr-12 p-2 hover:bg-slate-100 hover:border hover:border-slate-300 border-white border rounded-md cursor-pointer`}    
     >
       <div className="flex justify-between" {...listeners} {...attributes}>

       {/* removed for brevity */}

       </div>    
    </div>
  );
}
```

