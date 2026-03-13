<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'
// หมายเหตุ: ต้องรัน npm install chart.js vue-chartjs ก่อนนะ
import { Radar } from 'vue-chartjs'
import { Chart as ChartJS, RadialLinearScale, PointElement, LineElement, Filler, Tooltip, Legend } from 'chart.js'

ChartJS.register(RadialLinearScale, PointElement, LineElement, Filler, Tooltip, Legend)

const studentData = ref(null)
const chartData = ref({
  labels: ['Engineering', 'Problem Analysis', 'Modern Tools', 'Ethics', 'Teamwork'],
  datasets: [{
    label: 'คะแนน TABEE ของคุณ',
    data: [0, 0, 0, 0, 0], // ค่าเริ่มต้น
    backgroundColor: 'rgba(54, 162, 235, 0.2)',
    borderColor: 'rgb(54, 162, 235)',
  }]
})
const chartOptions = {
  responsive: true,
  scales: {
    r: {
      min: 0,
      max: 4, // ตามเกณฑ์ Rubric 0-4
      ticks: {
        stepSize: 1
      }
    }
  }
}

onMounted(async () => {
  try {
    const response = await axios.get('http://127.0.0.1:8000/student-stats/670xxx')
    const scores = response.data
    
    // อัปเดตข้อมูลกราฟ
    chartData.value = {
      labels: Object.keys(scores),
      datasets: [{
        label: 'คะแนน TABEE ของคุณ (Fake Data)',
        data: Object.values(scores),
        backgroundColor: 'rgba(66, 184, 131, 0.2)', // สีเขียว Vue
        borderColor: '#42b883',
        pointBackgroundColor: '#42b883',
      }]
    }
  } catch (error) {
    console.error("ดึงข้อมูลไม่ได้:", error)
  }
})
</script>

<template>
  <div class="container">
    <h1>ระบบ Student Portfolio (TABEE)</h1>
    <p>ยินดีต้อนรับคุณ วายุ (Kosang)</p>
    
    <div class="chart-container">
      <Radar :data="chartData" />
    </div>

    <div class="info">
      <h3>เป้าหมาย: วิเคราะห์จุดเด่นสะสมจากผลงาน</h3>
    </div>
  </div>
</template>

<style scoped>
.container {
  max-width: 800px;
  margin: 0 auto;
  text-align: center;
  padding: 2rem;
  font-family: sans-serif;
}
.chart-container {
  background: white;
  padding: 20px;
  border-radius: 15px;
  box-shadow: 0 4px 10px rgba(0,0,0,0.1);
  margin-top: 2rem;
}
h1 { color: #42b883; }
</style>