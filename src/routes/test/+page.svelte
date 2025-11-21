<script lang="ts">
	interface TestProps {
		name: string;
		age: number;
	}

	const name = $state<string>('test name');
	const htmlString = `<h1>HEADER</h1> 입니다.`;
	let count = $state<number>(1);

	const info = $state<TestProps>({
		name: 'TEST NAME',
		age: 2
	});

	let inputValue = $state<string>('input string');

	const onChangeInfo = (value: Partial<TestProps>) => {
		Object.assign(info, value);
	};

	const onChangeCount = (type: 'up' | 'down') => {
		if (type === 'up') {
			count += 1;
		} else {
			count -= 1;
		}
	};

	const list = $state<TestProps[]>([
		{
			name: 'test1',
			age: 1
		},
		{
			name: 'test2',
			age: 2
		},
		{
			name: 'test3',
			age: 3
		},
		{
			name: 'test4',
			age: 4
		},
		{
			name: 'test5',
			age: 6
		}
	]);

	const m = $state({ x: 0, y: 0 });

	const onHandlerPointermove = (event: PointerEvent) => {
		Object.assign(m, {
			x: event.clientX,
			y: event.clientY
		});
	};
</script>

<div class="flex flex-col" onpointermove={onHandlerPointermove}>
	<h1>TEST PAGE {name} {Math.round(m.x)} x {Math.round(m.y)}</h1>

	<div class="flex">{@html htmlString}</div>
	<div>
		<div>name:<span>{info.name}</span></div>
		<div>age:<span>{info.age}</span></div>
	</div>
	<input bind:value={inputValue} />
	<button
		onclick={() =>
			onChangeInfo({
				name: '111',
				age: 222
			})}>테스트 버튼 1</button
	>
	<button
		onclick={() =>
			onChangeInfo({
				name: '2222'
			})}>테스트 버튼 2</button
	>
	<button
		onclick={() =>
			onChangeInfo({
				age: 3333
			})}>테스트 버튼 3</button
	>
	<h1>{count}</h1>
	<div>
		{#if count > 3}
			<button
				onclick={() => {
					count = 0;
				}}>초기화</button
			>
		{/if}
		<button onclick={() => onChangeCount('up')}>+증가</button>
		<button onclick={() => onChangeCount('down')}>-감소</button>
	</div>
	<button
		onclick={() => {
			inputValue = 'test input';
		}}>input 값 변경</button
	>
	<!-- for 문 -->
	<button onclick={() => list.shift()}> Remove first thing </button>
	<ul>
		{#each list as item}
			<li>{item.name}:{item.age}</li>
		{/each}
	</ul>
</div>
