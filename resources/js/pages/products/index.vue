<script setup lang="ts">
import { Head, Link, router } from '@inertiajs/vue3';
import PlaceholderPattern from '@/components/PlaceholderPattern.vue';
import { dashboard } from '@/routes';
import products from '@/routes/products/index.js';
import Button from '@/components/ui/button/Button.vue';
import { Plus, Search, Pencil, Trash } from 'lucide-vue-next';
import { Product } from '@/types/index.js';
import {
  Table,
  TableBody,
  TableCaption,
  TableCell,
  TableFooter,
  TableHead,
  TableHeader,
  TableRow,
} from '@/components/ui/table'
import Input from '@/components/ui/input/Input.vue';

defineOptions({
    layout: {
        breadcrumbs: [
            {
                title: 'Dashboard',
                href: dashboard(),
            },
            {
                title: 'Products',
                href: products.index(),
            },
        ],
    },
});

const props = defineProps<{
    collection: Product,
    search: string | null,
}>()

console.log('collection', props.collection);

const onDelete = (product:any) => {
    if (window.confirm('Are you sure you want to delete this Product ?')) {
        router.delete(products.destroy({ product }));

    }
}

</script>

<template>
    <Head title="Products" />

    <div class="flex h-full flex-1 flex-col gap-4 overflow-x-auto rounded-xl p-4">
        <div class="absolute top-1.5 flex items-center justify-end gap-2 right-4">
            <Button>
                <Link :href="products.create()" class="flex gap-1">
                    <Plus /> Add Product
                </Link>
            </Button>
        </div>
        <div class="mb-0">
            <Form method="GET" :href="products.index()" class="flex gap-2">
                <Input name="search" :default-value="search ?? ''" placeholder="Search products..." class="max-w-sm" />
                <Button variant="secondary">
                    <Search class="mr-2 h-4 w-4" /> Search
                </Button>
            </Form>
        </div>
        <Table>
            <TableHeader>
                <TableRow>
                    <TableHead>Image</TableHead>
                    <TableHead>Name</TableHead>
                    <TableHead>Description</TableHead>
                    <TableHead class="text-end">Actions</TableHead>
                </TableRow>
            </TableHeader>
            <TableBody>
                <TableRow v-for="item in collection.data" :key="item.id">
                    <TableCell>
                        <img :src="item.image ? item.image : '/apple-touch-icon.png'" 
                        class="aspect-square bg-background h-10 w-10" />
                    </TableCell>
                    <TableCell>{{ item.name }}</TableCell>
                    <TableCell>{{ item.description }}</TableCell>
                    <TableCell class="text-end">
                        <Button variant="secondary" size="sm" class="mr-2" title="Edit">
                            <Link :href="products.edit(item.id)">
                                <Pencil />
                            </Link>
                        </Button>
                        <Button variant="destructive" size="sm" title="Delete" @click="onDelete(item.id)">
                            <Trash />
                        </Button>
                    </TableCell>
                </TableRow>
            </TableBody>
        </Table>
        <div class="mt-1 flex items-center justify-between">
            <div class="text-sm text-muted-foreground">
                Showing page {{ collection.meta.current_page }} of {{ collection.meta.last_page }} ({{ 
                    collection.meta.total }} total items)
            </div>
            <div class="flex gap-1" v-if="collection.meta.links.length > 3">
                <Button v-for="(link, index) in collection.meta.links" :key="index"  variant="ghost" size="sm" :disabled="!link.url" as-child>
                    <Link :href="link.url || '#'" :class="{ 'bg-accent': link.active} ">
                        <span v-html="link.label"></span>
                    </Link>
                </Button>

            </div>
        </div>
    </div>
</template>
