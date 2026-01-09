<script lang="ts">
	type Product = {
		id: number;
		name: string;
		price: number;
	};

	const products: Product[] = [
		{ id: 1, name: 'Manzana', price: 1.5 },
		{ id: 2, name: 'Plátano', price: 1.2 },
		{ id: 3, name: 'Naranja', price: 1.8 },
		{ id: 4, name: 'Fresa', price: 2.5 },
		{ id: 5, name: 'Uva', price: 3.0 }
	];

	let ticket: Product[] = [];

	function addProduct(product: Product) {
		ticket = [...ticket, product];
	}

</script>

<h1>Frutería - Sistema de Ticket</h1>

<div>
	<h2>Productos Disponibles</h2>
	{#each products as product}
		<button on:click={() => addProduct(product)} style="border: 1px solid #333; padding: 8px; margin: 4px; cursor: pointer;">
			{product.name} - {product.price.toFixed(2)}€
		</button>
		<br />
	{/each}
</div>

<h2>Ticket</h2>
<div>
    <ul>
    	{#each ticket as item, index}
    		<li>
    			{item.name} - €{item.price}
    		</li>
    	{/each}
    </ul>
</div>