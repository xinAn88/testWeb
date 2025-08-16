<template>

    <!-- 导航栏 -->
    <el-menu
        :default-active="activeIndex"
        class="el-menu-demo"
        mode="horizontal"
        router
    >
      <el-menu-item index="/index">首页</el-menu-item>
      <el-menu-item index="/matches">赛事</el-menu-item>
      <el-menu-item index="/createPost">发布新帖子</el-menu-item>
      <el-menu-item index="/forum">帖子列表</el-menu-item>
      <el-menu-item index="/profile">个人信息</el-menu-item>
      <el-menu-item index="/notification">通知</el-menu-item>
      <div class="flex-grow" />
      <el-button type="primary" @click="logout">退出登录</el-button>

    </el-menu>

    <!-- 轮播图 -->
    <el-carousel 
      indicator-position="outside" 
      :interval="5000" 
      type="card" 
      height="400px"
      v-if="teamImages.length > 0"
    >
      <el-carousel-item v-for="(image, index) in teamImages" :key="index">
        <div class="carousel-image-container">
          <img 
            :src="image.imageUrl" 
            :alt="image.description" 
            class="carousel-image"
          />
          <div class="image-description">{{ image.description }}</div>
        </div>
      </el-carousel-item>
    </el-carousel>

  <div class="teams-box">
    <el-row :gutter="32">
      <el-col
          v-for="team in teams"
          :key="team.id"
          :span="24"
          class="team-col"
      >
        <el-card shadow="hover" class="team-card">
          <div class="team-name">{{ team.name }}</div>
          <div class="carousel-controls">
            <el-button
                icon="el-icon-arrow-left"
                @click="prevPlayer(team.id)"
                :disabled="currentIndex[team.id] === 0"
                circle
                size="small"
            >
              &lt;
            </el-button>
            <div class="players-list">
              <div
                  v-for="player in visiblePlayers(team.id)"
                  :key="player.id"
                  class="player-rect"
              >
                <img
                    :src="player.imageUrl"
                    :alt="player.name"
                    class="player-img-rect"
                />
                <div class="player-name-rect">{{ player.name }}</div>
              </div>
            </div>
            <el-button
                icon="el-icon-arrow-right"
                @click="nextPlayer(team.id)"
                :disabled="isNextDisabled(team.id)"
                circle
                size="small"
            >
              &gt;
            </el-button>
          </div>
        </el-card>
      </el-col>
    </el-row>
  </div>

</template>

<script setup>
import { ref, onMounted } from 'vue'
import { useRouter } from 'vue-router'
import { ElMessage } from 'element-plus'
import axios from 'axios'

const router = useRouter()
const activeIndex = ref('/index')
const user = ref({
  username: '',
  role: '',
  email: ''
})
const teamImages = ref([])

// 获取用户信息
const getUserInfo = async () => {
  try {
    const response = await axios.get('/api/auth/current-user')
    if (response.data.code === 200) {
      user.value = response.data.data
    } else {
      ElMessage.error('获取用户信息失败')
      router.push('/login')
    }
  } catch (error) {
    ElMessage.error('获取用户信息失败')
    router.push('/login')
  }
}

// 获取球场图片
const getTeamImages = async () => {
  try {
    const response = await axios.get('/api/teams-images/all')
    if (response.data.code === 200) {
      teamImages.value = response.data.data
    } else {
      ElMessage.error('获取球场图片失败')
    }
  } catch (error) {
    ElMessage.error('获取球场图片失败')
  }
}

// 获取球员照片等信息
const teams = ref([])
const teamPlayers = ref({})
const currentIndex = ref({}) // { teamId: 当前窗口起始下标 }
const windowSize = 4

const getTeams = async () => {
  const res = await axios.get('/api/teams/all')
  if (res.data.code === 200) {
    teams.value = res.data.data.slice(0, 5)
    teams.value.forEach(team => {
      getPlayersForTeam(team.id)
      currentIndex.value[team.id] = 0
    })
  }
}

const getPlayersForTeam = async (teamId) => {
  const res = await axios.get(`/api/teams-people/by-team/${teamId}`)
  if (res.data.code === 200) {
    teamPlayers.value[teamId] = res.data.data
  }
}

// 获取当前窗口的球员
const visiblePlayers = (teamId) => {
  const players = teamPlayers.value[teamId] || []
  const start = currentIndex.value[teamId] || 0
  return players.slice(start, start + windowSize)
}

// 是否禁用右按钮
const isNextDisabled = (teamId) => {
  const players = teamPlayers.value[teamId] || []
  const start = currentIndex.value[teamId] || 0
  return start + windowSize >= players.length
}

// 上一张
const prevPlayer = (teamId) => {
  if ((currentIndex.value[teamId] || 0) > 0) {
    currentIndex.value[teamId]--
  }
}

// 下一张
const nextPlayer = (teamId) => {
  const players = teamPlayers.value[teamId] || []
  if ((currentIndex.value[teamId] || 0) + windowSize < players.length) {
    currentIndex.value[teamId]++
  }
}




// 退出登录
const logout = async () => {
  try {
    await axios.post('/api/auth/logout')
    localStorage.removeItem('user')
    ElMessage.success('退出成功')
    router.push('/login')
  } catch (error) {
    ElMessage.error('退出失败，请稍后重试')
  }
}

onMounted(() => {
  getUserInfo()
  getTeamImages()
  getTeams()
})
</script>

<style scoped>
.index-container {
  min-height: 100vh;
  background-color: #f5f7fa;
}

.el-menu-demo {
  padding: 0 20px;
}

.flex-grow {
  flex-grow: 1;
}

.main-content {
  padding: 20px;
  max-width: 1200px;
  margin: 0 auto;
}

.welcome-card {
  margin-top: 20px;
}

.card-header {
  text-align: center;
}

.user-info {
  padding: 20px;
}

.info-item {
  margin: 10px 0;
  font-size: 16px;
}

.label {
  font-weight: bold;
  margin-right: 10px;
  color: #606266;
}

.value {
  color: #303133;
}

.carousel-image-container {
  height: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}

.carousel-image {
  max-width: 100%;
  max-height: 350px;
  object-fit: cover;
  border-radius: 10px;
}

.image-description {
  margin-top: 10px;
  text-align: center;
  color: #606266;
}




/*球员信息盒子样式*/
/*.teams-box {
  margin: 32px 0;
}
.team-col {
  margin-bottom: 32px;
}
.team-card {
  border-radius: 16px;
  min-height: 220px;
  padding: 20px 10px 10px 10px;
  background: #f9f9f9;
}
.team-name {
  font-size: 22px;
  font-weight: bold;
  margin-bottom: 18px;
  text-align: center;
  color: #409EFF;
  letter-spacing: 2px;
}
.players-list {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  width: 90%;
  margin: 0 auto;
  gap: 20px 0;
}
.player-rect {
  width: 22%; /* 4个一行，留点间隙 */
  /*margin: 1%;
  background: #fff;
  border-radius: 10px;
  box-shadow: 0 2px 8px #eee;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 10px 0 12px 0;
  box-sizing: border-box;
  transition: box-shadow 0.2s;
}
.player-rect:hover {
  box-shadow: 0 4px 16px #bbb;
}
.player-img-rect {
  width: 100%;
  height: 100%;
  object-fit: cover;
  border-radius: 8px 8px 0 0;
}
.player-name-rect {
  font-size: 15px;
  color: #333;
  text-align: center;
  margin-top: 8px;
  font-weight: 500;
  word-break: break-all;
}
@media (max-width: 900px) {
  .player-rect { width: 45%; }
}
@media (max-width: 600px) {
  .player-rect { width: 95%; }
}*/
.teams-box {
  margin: 32px 0;
}
.team-col {
  margin-bottom: 32px;
}
.team-card {
  border-radius: 16px;
  min-height: 220px;
  padding: 20px 10px 10px 10px;
  background: #f9f9f9;
}
.team-name {
  font-size: 22px;
  font-weight: bold;
  margin-bottom: 18px;
  text-align: center;
  color: #409EFF;
  letter-spacing: 2px;
}
.carousel-controls {
  display: flex;
  align-items: center;
  justify-content: center;
}
.players-list {
  display: flex;
  flex-wrap: nowrap;
  justify-content: center;
  width: 90%;
  margin: 0 16px;
  gap: 20px 0;
}
.player-rect {
  width: 22%;
  margin: 1%;
  background: #fff;
  border-radius: 10px;
  box-shadow: 0 2px 8px #eee;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 10px 0 12px 0;
  box-sizing: border-box;
  transition: box-shadow 0.2s;
}
.player-rect:hover {
  box-shadow: 0 4px 16px #bbb;
}
.player-img-rect {
  width: 100%;
  height: 380px;
  object-fit: cover;
  border-radius: 8px 8px 0 0;
}
.player-name-rect {
  font-size: 15px;
  color: #333;
  text-align: center;
  margin-top: 8px;
  font-weight: 500;
  word-break: break-all;
}
</style>