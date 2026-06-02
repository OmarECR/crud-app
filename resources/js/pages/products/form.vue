<script setup lang="ts">
import { Head, Link, Form, usePage } from '@inertiajs/vue3';
import { dashboard } from '@/routes';
import products from '@/routes/products/index.js';
import Button from '@/components/ui/button/Button.vue';
import Label from '@/components/ui/label/Label.vue';
import Input from '@/components/ui/input/Input.vue';
import { Plus, Save, Upload } from 'lucide-vue-next';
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

const props = defineProps<{
    product: Product
}>()

const { url } = usePage();

const handleFileChange = (e: any) =>{
    let file = e.target.files[0];
    let reader = new FileReader();
    reader.onloadend = (file) => {
        props.product.image = reader.result as string;
    }
    reader.readAsDataURL(file);
}

const action = props.product.id ? products.update.form({ product: props.product.id }) : products.store.form();

</script>


<template>
    <Head title="Products" />

    <div class="flex h-full flex-1 flex-col gap-4 items-center rounded-xl p-4">
        <Form v-bind="action" v-slot="{ errors, processing }">
            <div class="-mt-16.5 mb-7.5 flex justify-between gap-4 md:w-200">
                <h1 class="text-2xl">
                    {{ url != '/products/create' ? 'Edit Product' : 'Create Product' }}
                </h1>
                <Button :disabled="processing">
                    <Save /> {{ processing ? 'Saving...' : 'Save Product' }}
                </Button>
            </div>
            <div class="grid gap-4 md:w-200">
                <div class="flex gap-4">
                    <div class="w-8/12">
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
                    <div class="w-4/12">
                        <Card class="m-4 p-4">
                            <div class="group relative grid place-items-center overflow-hidden rounded-md bg-muted transition-all hover:bg-primary/10 spect-square">
                                <input id="image" type="file" name="image" :defaultValue="product.image" 
                                @change="handleFileChange" class="absolute inset-0 z-10 cursor-pointer opacity-0" multiple />
                                <Upload class="hidden" />
                                <img :src="product.image ? product.image : '/apple-touch-icon.png'" class="h-40 w-40" />
                            </div>
                        </Card>
                    </div>
                </div>
            </div>
        </Form>
    </div>
</template>
