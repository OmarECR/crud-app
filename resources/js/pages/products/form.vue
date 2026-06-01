<script setup lang="ts">
import { Head, Link, Form } from '@inertiajs/vue3';
import { dashboard } from '@/routes';
import products from '@/routes/products/index.js';
import Button from '@/components/ui/button/Button.vue';
import Label from '@/components/ui/label/Label.vue';
import Input from '@/components/ui/input/Input.vue';
import { Plus, Save } from 'lucide-vue-next';
import Textarea from '@/components/ui/textarea/Textarea.vue';
import { Product } from '@/types/index.js';
import InputError from '@/components/InputError.vue';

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

defineProps<{
    product: Product
}>()

</script>


<template>
    <Head title="Products" />

    <div class="flex h-full flex-1 flex-col gap-4 items-center rounded-xl p-4">
        <Form v-bind="products.store.form()" v-slot="{ errors, processing }">
            <div class="-mt-16.5 mb-7.5 flex justify-between gap-4 md:w-200">
                <h1 class="text-2xl">Create Product</h1>
                <Button :disabled="processing">
                    <Save /> {{ processing ? 'Saving...' : 'Save Product' }}
                </Button>
            </div>
            <div class="grid gap-4 md:w-200">
                <Card class="md-4 p-4">
                    <div class="grid w-full gap-2 mb-4">
                        <Label for="name">Name</Label>
                        <Input id="name" name="name" :defaultValue="product.name" placeholder="Product name" />
                        <InputError :message="errors.name" class="mt-2" />
                    </div>
                    <div class="grid w-full gap-2 mb-4">
                        <Label for="name">Description</Label>
                        <Textarea id="description" name="description" :defaultValue="product.description" placeholder="Product description" />
                        <InputError :message="errors.description" class="mt-2" />
                    </div>
                    <div class="mt-8 flex justify-between md:w-200">
                        <Button variant="secondary">Cancel</Button>
                        <Button :disabled="processing">
                            <Save /> {{ processing ? 'Saving...' : 'Save Product' }}
                        </Button>
                    </div>
                </Card>
            </div>
        </Form>
    </div>
</template>
