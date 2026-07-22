<template>
    <div style="background: #f0f8ff; padding: 20px; border-radius: 10px; margin: 20px; text-align: center;">
        <h2 style="color: #2c3e50;">🎉 Mon premier composant Vue !</h2>
        <p style="color: #34495e;">Si tu vois ce message, Vue est bien installé et fonctionne !</p>
        <button @click="compter++" style="padding: 10px 20px; background: #3498db; color: white; border: none; border-radius: 5px; cursor: pointer;">
            Clique-moi ! ({{ compter }})
        </button>
    </div>
</template>
<script>
export default {
    data() {
        return {
            compter: 0
        }
    }
}
</script>