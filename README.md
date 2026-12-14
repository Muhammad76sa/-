package com.example.gamebooster

import android.app.Activity
import android.content.Context
import android.content.Intent
import android.content.pm.ApplicationInfo
import android.graphics.*
import android.graphics.drawable.GradientDrawable
import android.net.VpnService
import android.os.Bundle
import android.os.Handler
import android.os.Looper
import android.os.ParcelFileDescriptor
import android.view.Gravity
import android.view.View
import android.view.ViewGroup
import android.widget.*
import androidx.activity.result.contract.ActivityResultContracts
import androidx.appcompat.app.AppCompatActivity
import java.io.FileInputStream
import java.io.FileOutputStream
import java.net.DatagramPacket
import java.net.DatagramSocket
import java.net.InetSocketAddress
import java.nio.ByteBuffer
import kotlin.concurrent.thread

class MainActivity : AppCompatActivity() {

    private lateinit var pingValueText: TextView
    private lateinit var statusText: TextView
    private lateinit var timerText: TextView
    private lateinit var pkgText: TextView
    private lateinit var gameSpinner: Spinner
    private lateinit var boostButton: Button
    private lateinit var pingChart: PingChartView
    private lateinit var ringContainer: LinearLayout

    private val installedGames = mutableListOf<Pair<String, String>>()
    private val serverButtons = mutableListOf<Button>()

    // خوادم DNS سريعة لقياس البينغ الحقيقي (يمكنك استبدالها بـ IP خوادم VPS الخاصة بك)
    private val servers = listOf(
        ServerNode("الرياض", "1.1.1.1", 51820),
        ServerNode("دبي", "1.0.0.1", 51820),
        ServerNode("القاهرة", "8.8.8.8", 51820),
        ServerNode("فرانكفورت", "9.9.9.9", 51820)
    )
    private var selectedServer = servers[0]
    private var isBoosted = false
    private var sessionSeconds = 0
    private val uiHandler = Handler(Looper.getMainLooper())

    data class ServerNode(val name: String, val ip: String, val port: Int)

    companion object {
        @Volatile
        var isVpnRunning = false
        var activeRelayIp = "1.1.1.1"
        var activeRelayPort = 51820
    }

    private val vpnLauncher = registerForActivityResult(
        ActivityResultContracts.StartActivityForResult()
    ) { result ->
        if (result.resultCode == Activity.RESULT_OK) {
            setBoostState(true)
        } else {
            statusText.text = "الحالة: تم رفض إذن الشبكة"
            statusText.setTextColor(Color.parseColor("#FF4D4D"))
        }
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        window.statusBarColor = Color.parseColor("#0D1117")

        val scrollView = ScrollView(this).apply {
            setBackgroundColor(Color.parseColor("#0D1117"))
            isFillViewport = true
        }

        val root = LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
            setPadding(44, 48, 44, 48)
        }

        // العنوان
        val title = TextView(this).apply {
            text = "GAME BOOSTER PRO"
            textSize = 22f
            setTypeface(null, Typeface.BOLD)
            setTextColor(Color.parseColor("#00E5FF"))
            gravity = Gravity.CENTER
        }
        val subtitle = TextView(this).apply {
            text = "تسريع الألعاب وتوجيه حزم الشبكة"
            textSize = 12f
            setTextColor(Color.parseColor("#8B949E"))
            gravity = Gravity.CENTER
            setPadding(0, 6, 0, 36)
        }
        root.addView(title)
        root.addView(subtitle)

        // بطاقة المؤشر الدائري والرسم البياني
        val pingCard = LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
            gravity = Gravity.CENTER
            setPadding(32, 40, 32, 32)
            background = roundBox("#161B22", "#30363D", 44f)
        }

        ringContainer = LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
            gravity = Gravity.CENTER
            layoutParams = LinearLayout.LayoutParams(360, 360)
            background = circleRing("#FF4D4D")
        }

        val pingLabel = TextView(this).apply {
            text = "PING"
            textSize = 12f
            setTextColor(Color.parseColor("#8B949E"))
            gravity = Gravity.CENTER
        }
        pingValueText = TextView(this).apply {
            text = "--"
            textSize = 40f
            setTypeface(null, Typeface.BOLD)
            setTextColor(Color.parseColor("#00FF88"))
            gravity = Gravity.CENTER
        }
        val msUnit = TextView(this).apply {
            text = "ms"
            textSize = 13f
            setTextColor(Color.parseColor("#8B949E"))
            gravity = Gravity.CENTER
        }

        ringContainer.addView(pingLabel)
        ringContainer.addView(pingValueText)
        ringContainer.addView(msUnit)
        pingCard.addView(ringContainer)

        pingChart = PingChartView(this).apply {
            layoutParams = LinearLayout.LayoutParams(
                LinearLayout.LayoutParams.MATCH_PARENT, 150
            ).apply { topMargin = 28; bottomMargin = 20 }
        }
        pingCard.addView(pingChart)

        statusText = TextView(this).apply {
            text = "الحالة: غير متصل"
            textSize = 14f
            setTypeface(null, Typeface.BOLD)
            setTextColor(Color.parseColor("#8B949E"))
            gravity = Gravity.CENTER
        }
        timerText = TextView(this).apply {
            text = ""
            textSize = 12f
            setTextColor(Color.parseColor("#00E5FF"))
            gravity = Gravity.CENTER
            setPadding(0, 6, 0, 0)
        }
        pingCard.addView(statusText)
        pingCard.addView(timerText)
        root.addView(pingCard)

        // بطاقة اختيار اللعبة والخادم
        val controlCard = LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
            setPadding(32, 32, 32, 32)
            background = roundBox("#161B22", "#30363D", 44f)
            layoutParams = LinearLayout.LayoutParams(
                LinearLayout.LayoutParams.MATCH_PARENT,
                LinearLayout.LayoutParams.WRAP_CONTENT
            ).apply { topMargin = 28 }
        }

        val gameLabel = TextView(this).apply {
            text = "اختر اللعبة لتوجيه حزمها:"
            textSize = 13f
            setTextColor(Color.parseColor("#8B949E"))
            setPadding(0, 0, 0, 12)
        }
        controlCard.addView(gameLabel)

        gameSpinner = Spinner(this).apply {
            background = roundBox("#0D1117", "#30363D", 24f)
            setPadding(24, 20, 24, 20)
        }
        controlCard.addView(gameSpinner)

        pkgText = TextView(this).apply {
            text = "com.tencent.ig"
            textSize = 11f
            setTextColor(Color.parseColor("#8B949E"))
            setPadding(8, 8, 8, 24)
        }
        controlCard.addView(pkgText)

        val serverLabel = TextView(this).apply {
            text = "الخادم الوسيط:"
            textSize = 13f
            setTextColor(Color.parseColor("#8B949E"))
            setPadding(0, 0, 0, 12)
        }
        controlCard.addView(serverLabel)

        // شبكة أزرار الخوادم (2×2)
        val grid = GridLayout(this).apply {
            columnCount = 2
            rowCount = 2
            layoutParams = LinearLayout.LayoutParams(
                LinearLayout.LayoutParams.MATCH_PARENT,
                LinearLayout.LayoutParams.WRAP_CONTENT
            ).apply { bottomMargin = 28 }
        }

        servers.forEachIndexed { index, node ->
            val btn = Button(this).apply {
                text = node.name
                textSize = 13f
                isAllCaps = false
                layoutParams = GridLayout.LayoutParams().apply {
                    width = 0
                    height = 115
                    columnSpec = GridLayout.spec(index % 2, 1f)
                    rowSpec = GridLayout.spec(index / 2)
                    setMargins(8, 8, 8, 8)
                }
                setOnClickListener {
                    selectedServer = node
                    activeRelayIp = node.ip
                    activeRelayPort = node.port
                    updateServerButtons()
                }
            }
            serverButtons.add(btn)
            grid.addView(btn)
        }
        controlCard.addView(grid)
        updateServerButtons()

        boostButton = Button(this).apply {
            text = "تفعيل التسريع (BOOST)"
            textSize = 16f
            setTypeface(null, Typeface.BOLD)
            setTextColor(Color.parseColor("#061014"))
            background = roundBox("#00E5FF", "#00E5FF", 28f)
            layoutParams = LinearLayout.LayoutParams(
                LinearLayout.LayoutParams.MATCH_PARENT, 135
            )
            setOnClickListener {
                if (!isBoosted) {
                    val intent = VpnService.prepare(this@MainActivity)
                    if (intent != null) vpnLauncher.launch(intent)
                    else setBoostState(true)
                } else {
                    setBoostState(false)
                }
            }
        }
        controlCard.addView(boostButton)
        root.addView(controlCard)

        scrollView.addView(root)
        setContentView(scrollView)

        loadInstalledGames()
        startLoops()
    }

    private fun updateServerButtons() {
        serverButtons.forEachIndexed { idx, btn ->
            val selected = servers[idx].name == selectedServer.name
            if (selected) {
                btn.background = roundBox("#102A33", "#00E5FF", 22f)
                btn.setTextColor(Color.parseColor("#00E5FF"))
            } else {
                btn.background = roundBox("#0D1117", "#30363D", 22f)
                btn.setTextColor(Color.parseColor("#E6EDF3"))
            }
        }
    }

    private fun loadInstalledGames() {
        val pm = packageManager
        val apps = pm.getInstalledApplications(0)
        for (app in apps) {
            if ((app.flags and ApplicationInfo.FLAG_SYSTEM) == 0 && app.packageName != packageName) {
                val name = pm.getApplicationLabel(app).toString()
                installedGames.add(Pair(name, app.packageName))
            }
        }
        installedGames.sortBy { it.first }
        if (installedGames.isEmpty()) {
            installedGames.add(Pair("PUBG Mobile", "com.tencent.ig"))
        }

        val adapter = object : ArrayAdapter<String>(
            this, android.R.layout.simple_spinner_dropdown_item, installedGames.map { it.first }
        ) {
            override fun getView(pos: Int, convertView: View?, parent: ViewGroup): View {
                return (super.getView(pos, convertView, parent) as TextView).apply {
                    setTextColor(Color.WHITE)
                    textSize = 14f
                }
            }
        }
        gameSpinner.adapter = adapter
        gameSpinner.onItemSelectedListener = object : AdapterView.OnItemSelectedListener {
            override fun onItemSelected(p: AdapterView<*>?, v: View?, pos: Int, id: Long) {
                pkgText.text = installedGames[pos].second
            }
            override fun onNothingSelected(p: AdapterView<*>?) {}
        }
    }

    private fun setBoostState(enable: Boolean) {
        val targetPkg = installedGames[gameSpinner.selectedItemPosition].second
        activeRelayIp = selectedServer.ip
        activeRelayPort = selectedServer.port

        val intent = Intent(this, GameBoosterVpnService::class.java).apply {
            action = if (enable) "START" else "STOP"
            putExtra("PKG", targetPkg)
        }
        startService(intent)

        isBoosted = enable
        if (enable) {
            sessionSeconds = 0
            ringContainer.background = circleRing("#00FF88")
            statusText.text = "الحالة: متصل عبر (${selectedServer.name})"
            statusText.setTextColor(Color.parseColor("#00FF88"))
            boostButton.text = "إيقاف التسريع (STOP)"
            boostButton.background = roundBox("#FF4D4D", "#FF4D4D", 28f)
            boostButton.setTextColor(Color.WHITE)
        } else {
            ringContainer.background = circleRing("#FF4D4D")
            statusText.text = "الحالة: غير متصل"
            statusText.setTextColor(Color.parseColor("#8B949E"))
            timerText.text = ""
            boostButton.text = "تفعيل التسريع (BOOST)"
            boostButton.background = roundBox("#00E5FF", "#00E5FF", 28f)
            boostButton.setTextColor(Color.parseColor("#061014"))
        }
    }

    private fun startLoops() {
        // قياس زمن استجابة UDP حقيقي للخادم المختار كل ثانية
        thread(isDaemon = true) {
            while (!isFinishing) {
                val ping = measureUdpPing(selectedServer.ip, 53)
                uiHandler.post {
                    if (ping > 0) {
                        pingValueText.text = ping.toString()
                        val color = when {
                            ping < 70 -> "#00FF88"
                            ping < 130 -> "#FFD700"
                            else -> "#FF4D4D"
                        }
                        pingValueText.setTextColor(Color.parseColor(color))
                        pingChart.addPoint(ping, isBoosted)
                    } else {
                        pingValueText.text = "--"
                    }

                    if (isBoosted) {
                        sessionSeconds++
                        val m = String.format("%02d", sessionSeconds / 60)
                        val s = String.format("%02d", sessionSeconds % 60)
                        timerText.text = "مدة الاتصال: $m:$s"
                    }
                }
                Thread.sleep(1000)
            }
        }
    }

    private fun measureUdpPing(ip: String, port: Int): Int {
        return try {
            val socket = DatagramSocket()
            socket.soTimeout = 1200
            // حزمة استعلام DNS خفيفة لحساب زمن الذهاب والعودة الفعلي (RTT)
            val query = byteArrayOf(
                0x12, 0x34, 0x01, 0x00, 0x00, 0x01, 0x00, 0x00,
                0x00, 0x00, 0x00, 0x00, 0x01, 0x61, 0x00, 0x00, 0x01, 0x00, 0x01
            )
            val addr = InetSocketAddress(ip, port)
            val start = System.nanoTime()
            socket.send(DatagramPacket(query, query.size, addr))
            val resp = ByteArray(128)
            socket.receive(DatagramPacket(resp, resp.size))
            val rtt = ((System.nanoTime() - start) / 1_000_000L).toInt()
            socket.close()
            rtt.coerceAtLeast(1)
        } catch (_: Exception) {
            -1
        }
    }

    private fun roundBox(fillHex: String, strokeHex: String, radius: Float): GradientDrawable {
        return GradientDrawable().apply {
            setColor(Color.parseColor(fillHex))
            setStroke(3, Color.parseColor(strokeHex))
            cornerRadius = radius
        }
    }

    private fun circleRing(strokeHex: String): GradientDrawable {
        return GradientDrawable().apply {
            shape = GradientDrawable.OVAL
            setColor(Color.parseColor("#0D1117"))
            setStroke(12, Color.parseColor(strokeHex))
        }
    }

    // رسم بياني حي مدمج بدون مكتبات خارجية
    class PingChartView(context: Context) : View(context) {
        private val points = MutableList(28) { 80 }
        private var connected = false
        private val linePaint = Paint(Paint.ANTI_ALIAS_FLAG).apply {
            style = Paint.Style.STROKE
            strokeWidth = 6f
        }
        private val bgPaint = Paint().apply {
            color = Color.parseColor("#0B0F14")
        }

        fun addPoint(valMs: Int, isConn: Boolean) {
            connected = isConn
            points.add(valMs.coerceIn(10, 220))
            if (points.size > 28) points.removeAt(0)
            invalidate()
        }

        override fun onDraw(canvas: Canvas) {
            super.onDraw(canvas)
            canvas.drawRoundRect(0f, 0f, width.toFloat(), height.toFloat(), 24f, 24f, bgPaint)
            linePaint.color = Color.parseColor(if (connected) "#00FF88" else "#FF4D4D")
            val path = Path()
            val stepX = width.toFloat() / (points.size - 1)
            points.forEachIndexed { idx, v ->
                val norm = (v - 10f) / 210f
                val y = height - 16f - norm * (height - 32f)
                val x = idx * stepX
                if (idx == 0) path.moveTo(x, y) else path.lineTo(x, y)
            }
            canvas.drawPath(path, linePaint)
        }
    }

    // خدمة VpnService لتوجيه حزم اللعبة المختارة فقط
    class GameBoosterVpnService : VpnService() {
        private var vpnFd: ParcelFileDescriptor? = null

        override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
            if (intent?.action == "STOP") {
                stopVpn()
                stopSelf()
                return START_NOT_STICKY
            }
            val pkg = intent?.getStringExtra("PKG") ?: "com.tencent.ig"
            if (!isVpnRunning) {
                isVpnRunning = true
                thread { runTunnel(pkg) }
            }
            return START_STICKY
        }

        private fun runTunnel(targetPkg: String) {
            try {
                val builder = Builder()
                    .setSession("GameBoosterPro")
                    .addAddress("10.0.0.2", 32)
                    .addRoute("0.0.0.0", 0)
                    .addDnsServer(activeRelayIp)
                    .setMtu(1400)

                try {
                    builder.addAllowedApplication(targetPkg)
                } catch (_: Exception) { }

                vpnFd = builder.establish() ?: return
                val input = FileInputStream(vpnFd!!.fileDescriptor)
                val output = FileOutputStream(vpnFd!!.fileDescriptor)

                val udpSocket = DatagramSocket()
                protect(udpSocket)
                val relayAddr = InetSocketAddress(activeRelayIp, activeRelayPort)

                val recvThread = thread {
                    val buf = ByteArray(32767)
                    val pkt = DatagramPacket(buf, buf.size)
                    while (isVpnRunning) {
                        try {
                            udpSocket.receive(pkt)
                            output.write(pkt.data, 0, pkt.length)
                        } catch (_: Exception) {
                            break
                        }
                    }
                }

                val sendBuf = ByteBuffer.allocate(32767)
                while (isVpnRunning && !Thread.interrupted()) {
                    val len = input.read(sendBuf.array())
                    if (len > 0) {
                        udpSocket.send(DatagramPacket(sendBuf.array(), len, relayAddr))
                        sendBuf.clear()
                    }
                }
                recvThread.interrupt()
                udpSocket.close()
            } catch (_: Exception) {
            } finally {
                stopVpn()
            }
        }

        private fun stopVpn() {
            isVpnRunning = false
            try { vpnFd?.close() } catch (_: Exception) { }
            vpnFd = null
        }

        override fun onDestroy() {
            stopVpn()
            super.onDestroy()
        }
    }
}
