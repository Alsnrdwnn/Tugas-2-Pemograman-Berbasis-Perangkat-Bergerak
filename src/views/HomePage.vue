<template>
  <ion-page>
    <ion-header :transclucent="true">
      <ion-toolbar color="primary">
        <ion-title> Prakiraan Cuaca Jakarta </ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content :fullscreen="true" class="ion-padding">
      <h3>10 Data Suhu Per Jam</h3>

      <ion-list>
        <ion-item v-for="(item, index) in weatherData" :key="index">
          <ion-icon :icon="timeOutline" slot="start" color="medium"></ion-icon>
          <ion-label>
            <h2>Waktu : {{ item.time }}</h2>

            <p>Suhu : <strong>{{ item.temperature }}°C</strong></p>
          </ion-label>
        </ion-item>
      </ion-list>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
  import { IonContent, IonHeader, IonPage, IonTitle, IonToolbar, IonList, IonItem, IonLabel, IonIcon } from '@ionic/vue';
  import { timeOutline } from 'ionicons/icons';
  import { ref, onMounted } from 'vue';
  import axios from 'axios';

  const weatherData = ref<any[]>([]);

  const fetchWeather = async () => {
    try {
      const response = await axios.get('https://api.open-meteo.com/v1/forecast?latitude=-6.2&longitude=106.8&hourly=temperature_2m');
      response.data
      const data = response.data;

      const times = data.hourly.time.slice(0, 10);
      const temps = data.hourly.temperature_2m.slice(0, 10);

      weatherData.value = times.map((timeString: string, index: number) => {
        return {
          time: timeString.replace('T', ''),
          temperature: temps[index]
        };
      });
    } catch (error) {
      console.error('Terjadi Kesalahan saat mengambil data dengan axios:', error);
    }
  };

  onMounted(() => {
    fetchWeather();
  });
</script>


<style scoped>
h3 {
  margin-bottom: 20px;
}
</style>