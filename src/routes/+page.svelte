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

	function addToTicket(product: Product) {
		console.log('Producto añadido:', product);
	}
</script>

<h1>Frutería - Sistema de Ticket</h1>

<div>
	<h2>Productos Disponibles</h2>
	{#each products as product}
		<button onclick={() => addToTicket(product)} style="border: 1px solid #333; padding: 8px; margin: 4px; cursor: pointer;">
			{product.name} - {product.price.toFixed(2)}€
		</button>
		<br />
	{/each}
</div>

